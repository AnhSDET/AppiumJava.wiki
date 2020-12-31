### Whenever you use the URL, Java quire you to throw the exception **MalformedURLException**


`java.net.URL public URL(@NonNls @NotNull String spec)`
`throws java.net.MalformedURLException`
`Creates a URL object from the String representation.`
`This constructor is equivalent to a call to the two-argument constructor with a null first argument.`

`Params:`
`spec – the String to parse as a URL.`
`Throws:`
`java.net.MalformedURLException – if no protocol is specified, or an unknown protocol is found, or spec is null, or the parsed URL fails to comply with the specific syntax of the associated protocol.`
`See Also:`
`URL(URL, String)`
`External and inferred annotations:`
`@org.jetbrains.annotations.NonNls @org.jetbrains.annotations.NotNull`

### Instead of throwing the Exception, you can use the **try-catch** to have a meaningful message in the console log - see this [tutorial](https://www.youtube.com/watch?v=UlktcBntD6s&t=2296s) 31:00