I wanted to put in my form current date and tomorrow ...I thought it was a well know and easy problem in the age of Java8 and JS everywhere...

compromises:
- do everything in Java, it is easier
- force Thymeleaf dependencies (mainly for Java8) and avoid boot started

do something like :
<input id="create-form-createdOn" type="hidden" th:value="${#temporals.format(today, 'yyyy-MM-dd')}" />

references :
http://www.baeldung.com/dates-in-thymeleaf
