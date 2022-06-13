RabbitMQ Consumer is  the service that will be responsible for reading messages and processing them according to the needs of your own business logic. To set it up, enter the following:
# RabbitMQConsumer
```
package net.javaguides.springbootrabbitmqpoc.consumer;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.amqp.rabbit.annotation.RabbitListener;
import org.springframework.stereotype.Service;

@Service
public class RabbitMQConsumer {

    public final static Logger LOGGER = LoggerFactory.getLogger(RabbitMQConsumer.class);

    @RabbitListener(queues = "${rabbitmq.queue.name}")
    public void consumeMessage(String message){
        LOGGER.info(String.format("Message received -> %s", message));
    }
}

```
We configure consumers using the @RabbitListener annotation. The only argument passed here is the queues' name. Consumers are not aware here of exchanges or routing keys.

RabbitListener will trigger a logic inside Spring to find a converter from JSON to that specific class. 
