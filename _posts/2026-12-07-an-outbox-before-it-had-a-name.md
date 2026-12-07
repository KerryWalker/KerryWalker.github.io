---
layout: post
title: "An Outbox Before It Had a Name: The Transactional Outbox Pattern"
pillar: patterns
series: design-patterns
excerpt: "In 2010 I had to keep a third-party system's copy of our data in step with ours, and it could not be allowed to miss a change. What I built has a name now. Here is the code, what it got right, and the two places it falls short of the pattern as people describe it today."
tags:
  - design-patterns
  - csharp
  - dotnet
  - sql-server
---

Most of this series has been patterns from the 1994 book. This one is newer, and I came to it backwards. I recently went through some code I wrote in 2010 and found a complete implementation of something I would now call the transactional outbox. Nobody called it that then, or not anywhere I was reading. It was just the only arrangement that did not lose data.

## The problem

We had a system that owned users, groups and the schedules that applied to them. A customer also ran a third-party system from another vendor, and that system needed its own copy of the same users, groups and schedules. It had its own database and its own identifiers, and the only way to change anything in it was to send it a message over a socket and wait for the reply.

So every time somebody saved a user in our application, two things had to happen. Our database had to change, and the other system had to be told.

The obvious way to write that is in the save:

```csharp
SaveUser(user);              // our database
partner.SendUpdate(user);    // their system
```

And the obvious way is wrong in both directions. If the save commits and the send fails, because their service is down or the network has dropped, our system says the user exists and theirs does not, and nothing anywhere records that the two disagree. If you swap the lines and send first, the send can succeed and the save can roll back, and now they have a user we do not.

You cannot fix that with a `try` and a `catch`. There is no transaction that spans our database and somebody else's socket. Whatever order you pick, there is a moment between the two lines where the process can die, and the two systems are left out of step with no trace.

## Write the intention down, in the same transaction

The way out is to stop trying to do two things and do one. Do not send anything during the save. Instead, as part of the save, write a row that says "this needs sending".

```sql
CREATE TABLE SyncUpdate (
    Id           INT IDENTITY(1,1) PRIMARY KEY,
    EntityId     INT          NOT NULL,
    EntityType   TINYINT      NOT NULL,
    ExternalId   NVARCHAR(32) NULL,
    Status       TINYINT      NOT NULL,
    MessageInfo  XML          NOT NULL
)
```

What changed, what kind of thing it is, what the other system calls it, where it has got to, and the payload to send. And here is a real write to it, from the procedure that deletes a group:

```sql
BEGIN TRANSACTION

    -- ...work out what the other system needs to be told...

    DELETE FROM Group_Permission
    WHERE  GroupId = @groupId

    INSERT INTO SyncUpdate (EntityId, EntityType, ExternalId, Status, MessageInfo)
    VALUES (@groupId, 7, @externalId, 2, @messageInfo)

    -- ...the rest of the delete...

COMMIT TRANSACTION
```

The row goes in **inside the same transaction as the change it describes**. That is the whole trick. The database already knows how to make two writes to its own tables succeed or fail together, so either the group is deleted and there is a row saying the other system needs telling, or neither happened. The gap between the two lines in the naive version is gone, because there are no longer two systems involved in the save. There is one, and it is the one with transactions.

Notice the payload is worked out before the delete. Once the group and its links are gone there is nothing left to build the message from, so the procedure captures what it needs first and stores it on the row.

## Something else does the sending

Now a separate Windows service does the part that can fail, and it can take as long as it likes about it.

The service holds a queue of messages to send and works through it on one thread:

```csharp
while (_messagesForSending.Count != 0)
{
    var current = PeekAtNextMessage();
    tryCount++;

    if (client.SendBlockingRequestAndGetReply(current.RequestDocument, out var reply))
    {
        current.ResponseDocument = reply;
        OnNewReplyReceived(current);
        DeQueueNextMessage();
        tryCount = 0;
    }
    else if (client.Connected && tryCount > 4)
    {
        // failed too many times, move on
        DeQueueNextMessage();
        tryCount = 0;
    }

    if (!client.Connected) break;
}
```

Peek, send, wait for the reply, and only take it off the queue once the reply is in hand. If the connection drops, the message stays at the front and an outer loop reconnects every five seconds until the other side comes back. It is the same peek, process, dequeue shape as the [import pipeline]({% post_url 2026-11-07-steps-not-alternatives %}), for the same reason: you do not let go of the work until you know it is done.

The service finds out there is something to send without polling the table. A trigger on `SyncUpdate` passes inserted and updated rows to the notification mechanism the rest of the application already used, and the service receives them and turns each one into a message. So a save in the application reaches the other system in well under a second, when everything is up.

## Only the reply marks it done

This is the part I am most pleased to find I got right. The row is not marked as sent when the message goes out. It is marked when the other system says it has done it.

```csharp
var comparer = new MessageComparer(currentMessage);

if (comparer.CompareMessages())
{
    // update database to say it is done
    dataObject.UpdateAfterSuccessfulSync(syncUpdateId);
}
```

The comparer checks that the reply is for the request that was sent, per type of entity, before the row's status is set to up to date. If the other system answers with an error instead, the row is set to failed:

```csharp
if (exceptionNodes.Count > 0)
{
    dataObject.UpdateAfterFailureToSync(syncUpdateId);
}
```

Four states in all: up to date, needs updating, needs deleting, and update failed. The status is doing two jobs, which I would separate now. It says where the row is in its life, and for the two pending states it also says what to do. It was convenient and it works, but "needs deleting" is an instruction and "update failed" is an outcome, and they should not be values of the same column.

## The table is the truth, the notification is a convenience

Here is what makes it an outbox and not just a queue with a database behind it. When the service starts, before it does anything else, it does this:

```csharp
// Generating notifications from the SyncUpdate table
string incomplete = dataObject.GetAllIncompleteUpdates();

if (incomplete != string.Empty)
{
    var message = notificationBuilder.BuildNotificationAsXML("SYNC", changeData);
    OnNotificationReceived(this, new MessageReceivedEventArgs { Label = "SYNC", Message = message });
}
```

It reads every row that is still pending, in id order, dresses them up to look exactly like a notification that has just arrived, and feeds them through the same handler the live ones use.

So if the service was stopped for an hour, or the server was rebooted, or a notification simply went missing, nothing is lost. The changes were committed to the table by the application, which never knew or cared whether the service was running. When the service comes back it reads the table and catches up. The notification only ever made things faster. The table is what made them correct.

That separation is the pattern. The application's job ends at the commit. Delivery is somebody else's job, it can be retried for as long as it takes, and the two are joined by a table instead of a call.

## Where it falls short

Reading it sixteen years on, there are two gaps, and both are instructive.

**A message that fails five times is dropped from memory, not from the table.** The send loop gives up after five attempts on a live connection and moves on, which stops one bad message blocking everything behind it. The row is still pending in the table, so it is not lost. But nothing picks it up again until the service next restarts, because the only thing that rereads the table is the startup replay. A modern outbox polls the table on a timer as well, precisely so that a stuck row gets another go without anybody restarting anything. A timer that ran the same replay every few minutes would have closed that gap in about ten lines.

**A row the other system rejected stays rejected.** The replay skips rows marked failed, on the reasonable grounds that the other side has looked at the message and said no, so sending it again will get the same answer. That is defensible, but it means a failure caused by something temporary at their end is permanent at ours until a person intervenes. The application did flag the affected record as out of sync on screen, so somebody would see it. It still needed a human.

Neither is a flaw in the idea. Both are the bits that the pattern, as it is written up now, has had fifteen years of other people's incidents to add.

It is also at-least-once. If the reply is lost after the other system has applied the change, the message goes again. That was safe here because every message said "make this record look like this" and not "add one to this", so applying it twice left the same result. That property has a name too, idempotence, and an outbox depends on it.

## Where you have already met this

Any time you have seen a table called something like `EmailQueue` or `PendingNotifications`, written to by the application and drained by a scheduled job, you have seen the same idea. The textbook version publishes events to a message broker, but the broker is not the point. The point is that the thing you cannot do transactionally gets replaced by a row you can.

Frameworks do it for you now. Messaging libraries in .NET ship an outbox as a switch you turn on, and it creates the table, writes to it inside your transaction and runs the relay. What they are doing underneath is this.

## In short

If a change to your database has to be followed by telling another system, do not tell it in the same breath. Write a row saying it needs telling, in the same transaction as the change, and let something else do the telling.

Have the sender mark the row done only when the other side confirms. Make the table the source of truth, so that anything missed while the sender was down is picked up when it comes back, and reread the table on a timer as well as at startup so that a stuck row does not wait for a restart. Make the messages safe to apply twice, because sooner or later one will be.

I did not know it was called an outbox. I knew that every other arrangement I could think of lost a change sooner or later, and this one did not.
