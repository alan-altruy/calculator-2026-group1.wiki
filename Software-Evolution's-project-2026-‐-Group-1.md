# Overview

Our project is a calculator web app. It is capable of performing the four basic operations, exponential and trigonometric operations. It is possible to choose the domain in which we would like to perform our calculations. A reminder and an error message are there to accompany the user. The application can be used without a keyboard.

The project is hosted on AlwaysData and available at [Calculator](https://alan-altruy.alwaysdata.net/).

This project works with Java 25, Spring Boot, VueJS and Maven.

# Features of calculation
Our application contains :
- Basic operations (plus, minus, times and division)
- Advanced operations (modulo , power, absolute value, ...)
- Functions (logarithm and trigonometric)
- Constant values (pi, e, i and phi)

As I said, we can choose the domain where we want to compute : integer, real, rational and complex. Furthermore, integer division can be applied with the button "//" or a simple division in the integer domain. The precision for float numbers is 10^-10.

If the input is invalid, a message appears on the screen. Division by zero is also handled with an error message.

# Notation of the expression

Our calculator can understand : 
- infix _(15+8)*9-100_
- prefix _-(*(+(15 8) 9)100)_
- postfix _(((15 8)+ 9)* 100)-_

# Architecture
The tools used are **Spring Boot** for the backend and **VueJS** for the frontend.

`src/main/java/calculator` ~ Calculator's logical part

`src/main/java/calculator/rest` ~ REST API

`src/main/java/calculator/value` ~ Managing the domain

`src/main/java/calculator/operation` ~ Managing the operators and functions

`src/main/resources/static` ~ Frontend (HTML, css, JavaScript, ...)

`src/test/java/calculator` ~ Unit tests

`src/main/antlr4/calculator` ~ Parser

# API

## Endpoint evaluation
`POST /api/v1/evaluate`
### Request
```JSON
"(2 +(-(4 10) 1 20) 0)"
```
### Response
```JSON
{ result: "0" }
```

## Endpoint domain
`POST /api/v1/switchDomain`
### Request
```JSON
{ "domain": "INTEGER" }
```
### Description
Change the current calculation domain. Accepted values: `INTEGER`, `REAL`, `RATIONAL`, `COMPLEX`. No response body (void).

## Endpoint trigonometric mode
`POST /api/v1/switchTrigonometric`
### Request
```JSON
{ "trigono": "RAD" }
```
### Description
Change the angle mode used for trigonometric functions. Accepted values: `RAD` (radians) or `DEG` (degrees). No response body (void).

## Endpoint seed
`POST /api/v1/setSeed`
### Request
```JSON
{ "seed": "12345" }
```
### Description
Set the seed for the random generator (used by `RandomGenerator`). `seed` is a string representing a long integer. No response body (void).

## Endpoint accuracy
`POST /api/v1/setAccuracy`
### Request
```JSON
{ "accuracy": "10" }
```
### Description
Set the current precision used for calculations (integer). No response body (void).

# Reports and documentation

- [JaCoCo Coverage Report](https://github.com/alan-altruy/calculator-2026-group1/releases/latest/download/jacoco.zip)
- [PMD Report](https://github.com/alan-altruy/calculator-2026-group1/releases/latest/download/pmd.zip)
- [Surefire Test Reports](https://github.com/alan-altruy/calculator-2026-group1/releases/latest/download/surefire-reports.zip)
- [Java & API Documentation](https://github.com/alan-altruy/calculator-2026-group1/releases/latest/download/apidocs.zip)

# GUI
Buttons and input field come from uiverse.io.

The interface contains :
- Several buttons for numbers, operations, and functions
- Four buttons for the different domains
- A help text accessible via the **Help** button in the top-left corner; it closes automatically when clicking outside the help window.
- Some dynamic messages
- When an error occurs, an overlay appears for 2 seconds displaying the error message; it can also be dismissed by clicking anywhere on the screen.

The pink button indicates the current domain.

# To run it
### Backend
Open a terminal, go to the folder where you have *src* and run the following command :
```shell
mvn spring-boot:run
```
### Frontend
We can access the GUI with a browser through this link :
```text
http://localhost:8080
```

# Known issues and Enhacement
- Approximation : the calculator may have some precision issues regarding the decimals of a real.
- Error message : all errors (division by zero, invalid value and invalid input) are aggregated into a single error message.


# Automatic Deployment

The project is automatically deployed each time a new release is created on GitHub. A GitHub Actions workflow builds the application, generates the JAR file, and uploads it to the AlwaysData server. This ensures that the online version is updated automatically without manual intervention.

# Use of AI
Most of the unit tests were generated with AI, as during the practical work, in order to have a 100% coverage. AI was used as the basis for the interface (JavaScript and CSS) and to find some bugs (ideas from the location of them). I used AI to generate similar functions faster. For example, after writing sin, I generated cos and tan based on the same pattern.

# Team
- Altruy Alan [200161]
- Florea Radu [265188]
- Razanajao Aina [210447]