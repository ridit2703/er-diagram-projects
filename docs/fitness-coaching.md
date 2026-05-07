# Fitness Coaching Platform – ER Diagram

## Entities

### User
- Stores account details for both trainers and clients including authentication and role information.

### Trainer
- Contains trainer-specific information such as bio, specialization, and experience.

### Client
- Stores client fitness details like height, weight, gender, and fitness goals.

### Plan
- Represents fitness programs created by trainers including pricing, duration, and included services.

### Subscription
- Manages client subscriptions to fitness plans along with subscription status and renewal settings.

### Payment
- Records payment transactions related to subscriptions.

### Session
- Tracks scheduled interactions between trainers and clients through video, chat, or calls.

### Checkin
- Stores weekly client progress updates including weight, body fat percentage, and progress notes.

### Trainer_Feedback
- Maintains trainer feedback for client sessions or weekly check-ins.

---

# Short Explanation

This ER diagram models a Fitness Coaching Platform designed to connect trainers and clients through personalized fitness programs and online coaching.

The system manages user accounts where a user can act as either a trainer or a client. Trainers can create multiple fitness plans, and clients can subscribe to these plans through the `Subscription` module. Payments related to subscriptions are tracked in the `Payment` entity.

Clients and trainers can schedule online sessions for coaching and consultation. Clients can also submit weekly progress reports using the `Checkin` entity, allowing trainers to monitor improvements and provide personalized feedback through the `Trainer_Feedback` module.

Overall, the design supports user management, plan subscriptions, payment tracking, coaching sessions, progress monitoring, and trainer feedback in a scalable and organized manner.