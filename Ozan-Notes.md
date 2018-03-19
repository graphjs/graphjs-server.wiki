# SERVER
* follow(id), getThreads queries makes the server down
* Server ignores line breaks (on Messages)
* removeStar(url) needed (with star count in response)
* Comment functions needed (getComments, sendComment etc.)
* getGroups(id) needed (with member count in response)
* on getProfile(id) response, groups object is sentence case, needs to be camel case
* Group creator should automatically join the group
* is_read on getConversation's' should be updated on getConversation(with)
* getConversations should have unread message count