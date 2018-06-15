### What's a good place to define axios interceptors behaviour?
~~componentDidMount~~ 
WillMount! because in child's didMount we'll probably make API calls already. And by the time we do that, our interceptors should already have been set up!