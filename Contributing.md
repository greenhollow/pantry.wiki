There's a lot to be decided in the direction of this application, but I've laid out a basic plan.  Currently, there are three projects set up:
* [API](https://github.com/greenhollow/pantry/projects/1)
    * Symfony is already established as the base framework
    * Expect to implement the [FOSRestBundle](https://github.com/FriendsOfSymfony/FOSRestBundle) and [JMS Serializer](https://github.com/schmittjoh/JMSSerializerBundle)
    * Will ship with initial deployment migrations for basic data, but leaves room for custom data import
* [Front End](https://github.com/greenhollow/pantry/projects/2)
    * Not sure the technology that would be best here, not my forte, so open to someone taking the lead
    * I have it on good advice that this should be React, something about CRA being a good idea, and that [this is really cool](https://www.creative-tim.com/product/material-dashboard-react)
* [Security](https://github.com/greenhollow/pantry/projects/3)
    * Not worrying about this at first, but only to get functionality rolling - it will be a must at some point
    * This might depend on the choice of front end, but it could be either web session based or OAuth (the latter would facilitate mobile app creation without infrastructure changes, so it's more appealing)