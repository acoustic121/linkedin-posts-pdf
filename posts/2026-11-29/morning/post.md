# Morning Post -- 2026-11-29

**Topic:** Cloud & DevOps Tips

---

Every developer eventually builds two services that need to talk without breaking each other...
(with real examples you can use right now)

1. Queues (Point-to-Point)
 ↳ What: A digital waiting line where a sender drops a message and exactly one receiver picks it up.
 ↳ Command/Tool: az servicebus queue create
 Use Case: When your web shop needs to send a single PDF invoice to a customer after a purchase.

2. Topics and Subscriptions (Publish/Subscribe)
 ↳ What: A broadcast system where one sent message is copied to multiple different receivers at the same time.
 ↳ Command/Tool: az servicebus topic create
 Use Case: When a new user signs up, and you need to trigger both a welcome email and database setup simultaneously.

3. Dead-Letter Queues (DLQ)
 ↳ What: A side-drawer for broken or expired messages so they do not block the rest of the traffic.
 ↳ Command/Tool: az servicebus queue update --enable-dead-lettering-on-message-expiration true
 Use Case: When a bad email address blocks processing and you need to put it aside to inspect later.

4. Peek-Lock Mode
 ↳ What: A safety lock that lets you read a message and only deletes it once your code finishes processing it.
 ↳ Command/Tool: ServiceBusReceiver.receiveMessages()
 Use Case: When your processing server suddenly crashes mid-task, ensuring the message automatically goes back to the queue.

5. Message Sessions (FIFO)
 ↳ What: A setting that forces messages to be processed in the exact order they arrived.
 ↳ Command/Tool: az servicebus queue create --enable-session true
 Use Case: When a customer updates their shipping address twice, and you must apply change one before change two.

6. Scheduled Messages
 ↳ What: A feature that lets you send a message now but delay its delivery until a specific time in the future.
 ↳ Command/Tool: ServiceBusSender.scheduleMessageAsync()
 Use Case: When your app needs to send a subscription renewal reminder to a user exactly three days from now.

The best way to learn? Open a terminal and try these yourself.

My advice:
 ↳ Use Azure CLI to create your first Service Bus namespace—it's much faster than clicking around the portal.
 ↳ Don't forget to delete your test resources after playing around to avoid unexpected cloud bills.

Found this helpful? Follow me (Aman Raj Singh) for daily Cloud & DevOps tips

#CloudDevOps #DevOps #Azure #Beginners #CloudNative

Download the full PDF cheatsheet:
https://github.com/acoustic121/linkedin-posts-pdf/raw/main/posts/2026-11-29/morning/azure-service-bus-reliable-messaging-between-microservices-cheatsheet.pdf

---

*PDF: [azure-service-bus-reliable-messaging-between-microservices-cheatsheet.pdf](azure-service-bus-reliable-messaging-between-microservices-cheatsheet.pdf)*
