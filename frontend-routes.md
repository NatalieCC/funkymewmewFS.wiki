Components are organized as follows:
* ``` Root ```
  - ``` App ```
    - ``` NavBar ```
     - ``` (main component goes here) ```
     - ``` Footer ```

The following routes, defined in App, will render components between NavBar and Footer.
* ``` / ```
    - ``` Main Page ```
       - ``` PinsIndex ```
         - ``` PinsIndexItems ```
* ``` /login ```
    - ``` SessionForm ```
* ``` /signup ```
    - ``` SessionForm ```
* ``` /users/:userID ```
    - ``` Profile Component ```
    - ``` Board Index ```
    - ``` Pin Index ```   
* ``` /boards/new ```
    - ``` BoardForm ```
* ``` /boards/:boardId ```
    - ``` BoardShow ```
* ``` /boards/:boardId/edit ```
    - ``` BoardForm ```