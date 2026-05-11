# Reflection

### a. How much data your publisher program will send to the message broker in one run?

5 data.


### b. The url of: `amqp://guest:guest@localhost:5672` is the same as in the subscriber program, what does it mean?

Seperti yang disebutkan di repo subscriber, namun kali ini sebagai publisher, URLnya berfungsi sebagai tempat datanya akan dikirim. Kemudian, subscriber akan mem-fetch message dari URL ini.

### RabbitMQ
![alt text](rabbitmqssawal.png)