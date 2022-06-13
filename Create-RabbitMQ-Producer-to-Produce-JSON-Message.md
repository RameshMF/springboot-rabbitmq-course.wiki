# Create RabbitMQJsonProducer
```java
package net.javaguides.springbootrabbitmqpoc.publisher;

import net.javaguides.springbootrabbitmqpoc.dto.User;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.amqp.rabbit.core.RabbitTemplate;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.stereotype.Service;

@Service
public class RabbitMQJsonProducer {

    @Value("${rabbitmq.exchange.name}")
    private String exchange;

    @Value("${rabbitmq.json.routing.key}")
    private String routingKey;

    public final static Logger LOGGER = LoggerFactory.getLogger(RabbitMQJsonProducer.class);

    private RabbitTemplate rabbitTemplate;

    public RabbitMQJsonProducer(RabbitTemplate rabbitTemplate) {
        this.rabbitTemplate = rabbitTemplate;
    }

    public void sendMessage(User user){
        LOGGER.info(String.format("Message sent -> %s", user));
        this.rabbitTemplate.convertAndSend(exchange, routingKey, user);
    }
}
```
Make sure to use the routing key:
```
    @Value("${rabbitmq.json.routing.key}")
    private String routingKey;
```

# Run the Spring boot application for any errors