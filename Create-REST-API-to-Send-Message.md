# MessageController.java
```java
package net.javaguides.springbootrabbitmqpoc.controller;

import net.javaguides.springbootrabbitmqpoc.publisher.RabbitMQProducer;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;

@RestController
@RequestMapping("/api/v1")
public class MessageController {

    private RabbitMQProducer publisher;

    public MessageController(RabbitMQProducer publisher) {
        this.publisher = publisher;
    }

    @GetMapping("/publish")
    public ResponseEntity<String> publish(@RequestParam("message") String message){
        publisher.sendMessage(message);
        return ResponseEntity.ok("Message sent successfully ...");
    }
}
```
# Test from Browser or Postman
```
http://localhost:8080/api/v1/publish?message=hello%20world%20rabbitMQ
```
# See Messages in Log
# See the Message in RabbitMQ management website
