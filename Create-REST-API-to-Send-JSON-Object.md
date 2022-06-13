# MessageJsonController
```
package net.javaguides.springbootrabbitmqpoc.controller;

import net.javaguides.springbootrabbitmqpoc.dto.User;
import net.javaguides.springbootrabbitmqpoc.publisher.RabbitMQJsonProducer;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
@RequestMapping("/api/v1")
public class MessageJsonController {

    private RabbitMQJsonProducer jsonProducer;

    public MessageJsonController(RabbitMQJsonProducer jsonProducer) {
        this.jsonProducer = jsonProducer;
    }

    @PostMapping("/publish")
    public ResponseEntity<String> publish(@RequestBody User user){
        jsonProducer.sendMessage(user);
        return ResponseEntity.ok(" Json message sent successfully ..");
    }
}

```
# Test using Postman
URL:
```
http://localhost:8080/api/v1/publish
```
Json payload:
```json
{
    "id": 1,
    "firstName": "Ramesh",
    "lastName": "Fadatare"
}
```
# Check the logs
# Show the JSON messages in RabbitMQ management console