Here I'll document the process of learning how to animate with react-spring and how we're using animation in this project.
# React Spring
**React Spring** enables animatable values with spring-like motion. These animatable values are usable everywhere, whether it be for your css properties (most common use case prob), or html attributes. We opted to go with v9.0.0 (unreleased, but most updated version) due to several new behaviors. 
## Essential v9.0.0 Behaviors ([Link to v9.0.0 specs](https://www.react-spring.io/log))
### Async animation scripts can no longer be cancelled by props updating, only by other scripts running.
- Allows us to use React setter functions within async without rerunning the scripts
- Allows us to override scripts imperatively, which is useful for auto-play and the various controls involved that can interrupt each other.

### Async animation scripts can now include any config acceptable by useSpring.
- This allows us to have more control over scripting, especially when it comes to our auto-play animations, where we constantly need to change config to accomodate various controls.

### Stop actually stops animations (and even delayed animations!)
- This allows us to trust the stop function :)
# Animation Use Cases
