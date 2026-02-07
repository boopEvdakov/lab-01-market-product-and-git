## Product Choice
telegram.

<https://web.telegram.org/>

good and secure messenger.
## Main components
![Telegram Component Diagram](/docs/diagrams/out/telegram/component-diagram/Component%20Diagram.svg)

Mobile App (iOS/Android) — This is the main Telegram app on your phone that you use to send messages, make calls, and share photos with your contacts.

Notification/Updates Service — This is the system that gives you those pop-up alerts on your phone when you get a new message or someone reacts to your post.

Media & File Service — This part handles all the photos, videos, and documents you send and receive, making sure they get uploaded, stored, and delivered properly.

Bot API Server — This is what allows people to create those automated chat helpers (bots) that can tell you the weather, send reminders, or play games inside Telegram.

Push Services (FCM/APNs) — These are outside services from Google (FCM) and Apple (APNs) that actually deliver the message notifications to your phone when the Telegram app isn't open.
## Data flow
![Telegram Sequence Diagram](/docs/diagrams/out/telegram/sequence-diagram/sequence%20Diagram.svg)
Selected Group:  Send Message.

What happens:
After the media file is uploaded, the client sends a message referencing that file. The system validates the user's session, saves message metadata to the database, assigns a message ID, updates the chat sequence counter, and returns a success confirmation.

Component communication:

Mobile App → Message Service (Step 9):

Sends: sendMessage(peer=Bob, input_file=file_id_A) RPC call

Contains: recipient ID, file reference, message text, metadata

Message Service → Auth Service (Step 10):

Sends: Session validation request

Checks if Alice's session is active and authorized

Auth Service → Message Service (Step 11):

Returns: "OK" (session valid) or authentication error

Message Service → Shared DB (Step 13):

Sends: Complete message data for persistence

Saves to Alice's outbox and Bob's inbox

Message Service → State Cache (Step 14):

Updates: Chat sequence counter (pts++) for sync across devices

Message Service → Mobile App (Step 16):

Returns: Success confirmation with assigned message_id

Client shows single checkmark (Step 17)
## Deployment
![Telegram Deployment Diagram](/docs/diagrams/out/telegram/deployment-diagram/Deployment%20Diagram.svg)
Client Layer (User Devices):

Mobile/Desktop apps run directly on user devices

Web client runs in user browsers

Edge/Connection Layer:

Deployed at Telegram's data center edges

MTProto Gateways handle client connections

Bot API Frontend processes bot requests

Compute Cluster (App Engine):

Containerized services (Media, Auth, Message, Channel, Push)

Runs as scalable microservices in Kubernetes/Docker

In-Memory Cluster:

State Cache (Redis) for sessions and state data

Located near Compute Cluster for low latency

Storage Cluster:

Shared Chat DB (sharded custom database)

Event Bus Cluster (Kafka) for event processing

Distributed across data centers

External Ecosystem:

SMS Providers (Twilio) and Push Services (FCM/APNs)

External services integrated via APIs

## Assumptions
State Cache handles pts counters for immediate sync across devices, not the main DB.

DFS deduplicates media files to store one physical copy for multiple users.

Event Bus is multi-DC replicated to prevent lost messages during outages.

## Open questions
How exactly is the State Cache synchronized across data centers when a user switches between DCs mid-session?

What specific sharding strategy does the Shared Chat DB use—by user_id, chat_id, or a hybrid approach—and how are rebalancing and hot partitions handled?

How are end-to-end encrypted secret chats processed at the server layer, given they should have no persistent storage or message visibility on Telegram's side?