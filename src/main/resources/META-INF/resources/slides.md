<!-- .slide: data-background-color="#FFFFFF" -->

# Presentation Title

## Subtitle Goes Here

*A short description of what this talk is about*

<br>

**Your Name**, Your Role

Note: Speaker notes go here. They are visible in the presenter view (press S).

---

<!-- .slide: data-background-color="#4595EB" -->

## Chapter 1: Getting Started

Use chapter dividers to organize your talk into sections.

---

## A Content Slide

This is a regular content slide with bullet points:

- First point with **bold emphasis**
- Second point with *italic text*
- Third point with `inline code`

<div class="key-message">Use key-message boxes to highlight important takeaways.</div>

Note: Add speaker notes below the Note: separator on any slide.

---

## Code Example

Show code with syntax highlighting:

```java
@Path("/api/hello")
public class HelloResource {

    @GET
    @Produces(MediaType.TEXT_PLAIN)
    public String hello() {
        return "Hello from Quarkus!";
    }
}
```

---

## Data in Tables

| Feature       | Description                    |
|---------------|--------------------------------|
| **Hot Reload**| Change code, see it instantly  |
| **Dev Services** | Auto-start dependencies     |
| **Extensions**| 600+ ready-to-use extensions   |

---

## Images

<!-- .slide: style="text-align: center;" -->

Place images in the `images/` directory and reference them:

`<img src="images/your-image.png" alt="Description" style="max-height: 400px;">`

---

<!-- .slide: data-background-color="#4595EB" -->

## Chapter 2: Live Demos

Embed interactive demos directly in your slides.

---

## Live Demo: WebSocket Chat

<div>
<div class="demo-panel demo-chat">
    <div class="chat-messages"></div>
    <div class="chat-input-row">
        <input type="text" class="chat-input" placeholder="Type a message...">
        <button class="chat-send">Send</button>
    </div>
</div>
<p>This chat panel connects to the WebSocket endpoint at /ws/chat. Edit ChatWebSocket.java to change the behavior.</p>
</div>

Note: Speaker notes for the WebSocket demo slide.



---

## Live Demo: REST API

<div class="demo-panel demo-rest">
    <div class="rest-result"></div>
    <div class="chat-input-row">
        <input type="text" class="chat-input rest-input" placeholder="Type a message to echo...">
        <button class="chat-send rest-send">Send</button>
    </div>
</div>

Note: This panel calls the REST endpoint at /api/demo/echo. Edit DemoResource.java to add more endpoints.

---

<!-- .slide: data-background-color="#4595EB" -->

## Thank You!

Questions?
