> "Personally, I prefer changing the method signature to:

> public ResponseEntity<?>
> This gives the advantage of possibly returning an error message as single item for services which, when ok, return a list of items.

> When returning I don't use any type (which is unused in this case anyway):

> return new ResponseEntity<>(entities, HttpStatus.OK);"

https://stackoverflow.com/questions/26320106/spring-return-responsebody-responseentitylistjsonobject