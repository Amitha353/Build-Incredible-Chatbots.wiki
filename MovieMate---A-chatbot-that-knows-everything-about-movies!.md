## Movie Mate - Smart (NLP) Chatbot
* It uses the wit.ai services.

wit.ai
------
* It was acquired in 2015 by Facebook.
* Provides speech & text recognition and processing as a service.
* Uses machine learning and natural language processing.
* [wit.ai](https://wit.ai/) - 40+ languages, large community, free for commercial applications as well.
#### Speech/Text -------> wit.ai --------> Entities (intent / other entities);
* wit can be used directly over http.
* It has ready to use SDKs for Ruby, Python and Nodejs.
* Login in - your developed apps will be displayed on the dashboard.
* In order to create new App - "+" , language, private/public.

### wit.ai | Intent & Training
* Click on the app -> understanding -> Create the intent and entities.
    * tell me about war of the worlds.
        * intent - movieinfo
        * movie  - "war of the worlds"  (entites)
        * validate
    * click on the entities - see all the training data.

### Built-in NLP and wit.ai
* Built-in NLP <------> FB Messenger <-------> Chatbot (Nodejs APP)
* Built-in NLP automatically parse messages into fundamental entities.
   * Hi, I'll meet you tomorrow at 10 am.
   * entities:{ greetings: [{confidence: 0.9689, value: true}], datetime: [{confidence: 0.9509, value: 'Sun...}]}

#### wit.ai <---> Built-in NLP <---> FB Messenger (Query) <---> Nodejs chatbot App -> entities.

* developers.facebook App - built-in NLP section - Turn it on.
* wit.ai - settings - server access token - copy.
* Back in developers.facebook App ---> built-in NLP section 
    * select the page.
    * Paste Wit Token - save.

### Extracting Entities
#### FB Messenger <---> FBeamer <--> Extract entity values <---> getMoviesData --(The MOVIE DB) -- getDirector() ---> createResponse --> FBeamer <--> FBMessenger

### Movie Database Application
* [themoviedb](https://www.themoviedb.org)
* Sign up and login.
* Profile -> Settings -> API
* Generate the API Key -> by providing basic Info.
* Insert the generated key in the (tmdb) config/development.json file.

### Understanding the Movie API
* [Developers - themoviedb](https://developers.themoviedb.org)
* For movies -> Search -> Search movies
* GET / search/movie
    - Try it out tab
        - Variables: api.key -> insert the tmdb key generated previously.
        - Query String - Query - (Movie Name)
        - Send Request.
* GET /movie/{movie_id}/credits

### Summary
* Built a simple Q&A chatbot.
* Understood NLP helps build smarter chatbots.
* Introduced to Wit.ai.
* Used Movie DB to fetch movie related information.
