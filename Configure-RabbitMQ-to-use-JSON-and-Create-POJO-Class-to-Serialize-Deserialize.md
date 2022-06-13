In this lecture, we will configure RabbitMQ to Serialize/Deserialize Java object. Also, we will create a simple POJO Class to Serialize/Deserialize.

We will create a separate queue to store JSON messages.

Now total we have two queues.

# Change RabbitMQConfig class

imports
```
import org.springframework.amqp.support.converter.Jackson2JsonMessageConverter;
import org.springframework.amqp.support.converter.MessageConverter;
```
Json configuration
```

    @Value("${rabbitmq.queue.json.name}")
    private String jsonQueue;

    @Value("${rabbitmq.json.routing.key}")
    private String routingKeyJson;

    // queue to store json messages
    @Bean
    public Queue jsonQueue(){
        return new Queue(jsonQueue);
    }

    // binding between exchange and routing key for javaguides_json queue
    @Bean
    public Binding bindingJson(){
        return BindingBuilder
                .bind(jsonQueue())
                .to(topicExchange())
                .with(routingKeyJson);
    }

    @Bean
    public MessageConverter messageConverter(){
        return new Jackson2JsonMessageConverter();
    }

    @Bean
    public AmqpTemplate amqpTemplate(ConnectionFactory connectionFactory){
        RabbitTemplate rabbitTemplate = new RabbitTemplate(connectionFactory);
        rabbitTemplate.setMessageConverter(messageConverter());
        return rabbitTemplate;
    }
```
# application.properties
Add below two properties to the application.properties file
```
rabbitmq.queue.json.name=javaguides_json
rabbitmq.json.routing.key=javaguides_json_routing_key
```
Complete code:
```java
package net.javaguides.springbootrabbitmqpoc.config;

import org.springframework.amqp.core.*;
import org.springframework.amqp.rabbit.connection.ConnectionFactory;
import org.springframework.amqp.rabbit.core.RabbitTemplate;
import org.springframework.amqp.support.converter.Jackson2JsonMessageConverter;
import org.springframework.amqp.support.converter.MessageConverter;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class RabbitMQConfig {

    @Value("${rabbitmq.queue.name}")
    private String queue;

    @Value("${rabbitmq.queue.json.name}")
    private String jsonQueue;

    @Value("${rabbitmq.exchange.name}")
    private String exchange;

    @Value("${rabbitmq.routing.key}")
    private String routingKey;

    @Value("${rabbitmq.json.routing.key}")
    private String routingKeyJson;

    @Bean
    public Queue queue(){
        return new Queue(queue);
    }

    // queue to store json messages
    @Bean
    public Queue jsonQueue(){
        return new Queue(jsonQueue);
    }

    @Bean
    public TopicExchange topicExchange(){
        return new TopicExchange(exchange);
    }

    // binding between exchange and routing key for javaguides queue
    @Bean
    public Binding binding(){
        return BindingBuilder
                .bind(queue())
                .to(topicExchange())
                .with(routingKey);
    }

    // binding between exchange and routing key for javaguides_json queue
    @Bean
    public Binding bindingJson(){
        return BindingBuilder
                .bind(jsonQueue())
                .to(topicExchange())
                .with(routingKeyJson);
    }

    @Bean
    public MessageConverter messageConverter(){
        return new Jackson2JsonMessageConverter();
    }

    @Bean
    public AmqpTemplate amqpTemplate(ConnectionFactory connectionFactory){
        RabbitTemplate rabbitTemplate = new RabbitTemplate(connectionFactory);
        rabbitTemplate.setMessageConverter(messageConverter());
        return rabbitTemplate;
    }
}

```
# User
```java
package net.javaguides.springbootrabbitmqpoc.dto;

import lombok.Data;

@Data
public class User {
    private int id;
    private String firstName;
    private String lastName;
}
```

