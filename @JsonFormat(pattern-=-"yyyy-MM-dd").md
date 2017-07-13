I like TDD. 
I do think it is a good set of principle on which we can design and code more efficiently.

So I start from the beginning, (start.spring.io), but no controllers, no services...start from the model and the json serialization.

Jackson rules and comes with my favourite framework, but it took me quite a lot before finding that

`@JsonFormat(pattern = "yyyy-MM-dd")`
`private LocalDate created;   `
                             
does not work with java.time.* 
I remember I used it before, but it was with a little java.util.Date.

so, despite this good reference:
http://www.baeldung.com/jackson-jsonformat

I struggled a little and then resigned to do a couple of serializer and deserializer 

`@JsonSerialize(using = LocalDateSerializer.class)`

`@JsonDeserialize(using = LocalDateDeserializer.class)`

`private LocalDate due;`

thanx 
https://kodejava.org/how-to-format-localdate-object-using-jackson/

