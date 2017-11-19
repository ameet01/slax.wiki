### Root
    * Provider
       * HashRouter
            * App

### App
    * AuthRoute
        * SplashPage - "/"
    * AuthRoute
        * SessionFormContainer - "/signup"
            * SessionForm
        * SessionFormContainer - "/login"
            * SessionForm
    * ProtectedRoute
        * MainContainer
        * /channels/:id

### SplashPage
    * Header
    * SessionButtonContainer
    * Footer

### MainContainer
    * MainLeftNav
         * HeaderContainer
         * ChannelListContainer
             * NewChannelForm
         * DirectMessageContainer
             * NewDMForm
         * AboutMe
    * Route: MainView - /channels/:id
        * MainHeaderContainer
            * ChannelHeader
        * MainChatContainer
            * ChannelMessagesIndex
                * ChannelMessageItem
            * ChannelSideBar (Bonus)
                * ChannelSideBarHeader
                * ChannelSideBarUserIndex
                     * ChannelSideBarUserItem
        * NewMessageContainer
            * NewMessageForm


    