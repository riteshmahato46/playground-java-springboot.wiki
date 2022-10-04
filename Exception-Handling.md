We have a global exception handler `RestControllerAdvice` that can capture any thrown exception in a templatized way and deliver the appropriate Http response for that exception.

### Adding new Exception Handler
Add the 3 annotations

    @ResponseBody
    @ExceptionHandler(<Exception.class>)
    @ResponseStatus(<HttpStatus>)

Create a method that takes a request, response and an exception (same type as annotated) as params. Return a proper http response as appropriate for your exception or you can use our default Http Response template for exceptions `GenericExceptionResponse`.