# RabbitMQJsonConsumer
```
package net.javaguides.springbootrabbitmqpoc.consumer;

import net.javaguides.springbootrabbitmqpoc.dto.User;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.amqp.rabbit.annotation.RabbitListener;
import org.springframework.stereotype.Service;

@Service
public class RabbitMQJsonConsumer {

    public final static Logger LOGGER = LoggerFactory.getLogger(RabbitMQJsonConsumer.class);

    @RabbitListener(queues = "${rabbitmq.queue.json.name}")
    public void consumeMessage(User user){
        LOGGER.info(String.format("Message received -> %s", user.toString()));
    }
}
```
Make sure to use the javaguides_json queue:
```
 @RabbitListener(queues = "${rabbitmq.queue.json.name}")
```
# Run spring boot application to test
# Show logs for producer and consumer