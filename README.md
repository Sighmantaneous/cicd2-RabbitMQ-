# cicd2-RabbitMQ-


• What is the difference between two consumers sharing one queue and two subscriber queues bound to a fanout exchange?

Two consumers on one queue compete for messages. with fanout each queue gets its own copy of message

• When Analytics was stopped, what happened to its Ready count and to Notification processing?

Ready count increased as messages continued. Notification continued working away on its own copies

• What is the difference between order.* and order.#? Give an example that matches one but not the other.

.* matches one word while .# matches nothing or more test.test2.test3 would fail test.* but pass test.# 

• Why did the event_listener.py program work for different queues without new Python code?

it takes the queue name as an arguement, it is a decoupled function that can use different queues based on name passed.

• What is a poison message, and why does dead lettering require a configured route?

It is a message that fails repeatedly that RabbitMQ doesnt know what to do with it, 
Dead lettering needs a configured for the queue so rabbitMQ knows where to send dead letter