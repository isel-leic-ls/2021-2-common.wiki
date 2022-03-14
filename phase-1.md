## Goals ##

The Software Laboratory project is comprised by the analysis, design and implementation of an information system to manage physical activities, like running or cycling. 
Its development is divided into 4 phases, with incremental requirements published before the beginning of each phase.

## Domain

* A _user_ is characterized by a name and an unique email.

* A _sport_ is characterized by a name and a description.

* A _route_ is characterized by the start and end location, and a distance.

* An _activity_ is characterized by a unique number, a date and a duration time. Each activity is also associated to a user, a sport, and optionally to a route. 

## Management application

On the first phase, the interaction with the information system is done via the execution of commands on a console application.

If the application is executed with empty arguments, then it should enter into an interactive mode. In this mode, the application repeatedly reads a line from the standard input and executes the corresponding command. This repetition is stopped by the execution of the EXIT command.

If the application is called with arguments, then these are interpreted as a command. After the execution of the command defined by those arguments, the application must terminate.

Each command is defined using the following generic structure

```
{method} {path} {parameters}
```

where

* the `method` defines the type of action to perform (e.g. `GET` or `POST`).
* the `path` defines the resource on which the command is executed (e.g. `/users` or `/users/1500`).
* the `parameters` is a sequence of `name=value` pairs, separated by `&` (e.g. `name=First+Last&email=example@email.com`). The same name can appear multiple times.

Example: `POST /users name=First+Last&email=example@email.com` 

## Phase 1 requirements

For phase 1, the management application must support the following commands.

#### User Management

* `POST /users` - creates a new user, given the following parameters

  * `name` -  the user's name   
  * `email` - the user's unique email.

  This command returns the user's unique identifier.
 
* `GET /users/{uid}` - returns the details for the user identified by `uid`
   
* `GET /users` - returns the list of users.

#### Route Management

* `POST /routes` - creates a new route, given the following parameters

  * `startLocation` -  the route start location name   
  * `endLocation` - the route end location name.
  * `distance` - the route distance in km (e.g. 15.2)

  This command returns the route unique identifier.
 
* `GET /routes/{rid}` - returns the details for the route identified by `rid`
   
* `GET /routes` - returns the list of routes.


#### Sports and Activities Management

* `POST /sports` - creates a new sport, given the following parameters
    * `name` - the sport's name.
    * `description` - the sport's description.  

  This command returns the sport's unique identifier.

* `GET /sports` - returns a list with all sports.

* `GET /sports/{sid}` - returns the detailed information for the sport identified by `sid`.

* `POST /sports/{sid}/activities` - creates a new activity for the sport identified by `sid`, given the following parameters
    * `uid` - user identifier 
    * `duration` - duration time in the format `hh:mm:ss.fff`
    * `date` - activity date in the format `yyyy-mm-dd` 
    * `rid` - route identifier (optional)

  This command returns the physical activity unique identifier.

* `GET /sports/{sid}/activities` - returns all the activities for the sport identified by `sid`.

* `GET /sports/{sid}/activities/{aid}` - returns the full information for the activity `aid`.

* `GET /users/{uid}/activities` - returns all the activities made from the user identified by `uid`. 

* `GET /tops/activities` - returns a list with the activities, given the following parameters
  * `sid` - sport identifier
  * `orderBy` - order by duration time, this parameter only has two possible values - ascending or descending   
  * `date` - activity date (optional)
  * `rid` - route identifier (optional)

 
### Other

* `EXIT /` - terminates the application.

## Path templates ##

In the previous command definitions, the command's path is defined by a _path template_, which is a string such as `/users/{uid}`, that simultaneously defines:
* A predicate over strings.
  * E.g. the string `/users/1500` satisfies the template `/users/{uid}`.
  * E.g. the string `/sports/123` does not satisfy the template `/users/{uid}`.
* A way to extract parameter values from a path that satisfies the predicate.
  * E.g. given the string `/sports/123/activities/42` and the template `/sports/{sid}/activities/{aid}`, then the _path parameter_ `sid` is `123` and the _path parameter_ `aid` is `42`.

## Non-functional requirements ##

The following non-functional requirements will be highly valued. 
* Readability.
* Testability, including on machines not belonging to the development team.

## Additional information ##

See [docs](https://github.com/isel-leic-ls/2021-2-common/tree/master/docs) for additional information about designing and implementing this application.

## Report

The phase 1 delivery must include a technical report, present in the repository `docs` folder, using the following [template](https://github.com/isel-leic-ls/2021-2-common/tree/main/docs/templates).


## Delivery date

The project must be delivery until April 25 (end of week 5), via the creation of a 0.1.0 tag on the GitHub repository. 
