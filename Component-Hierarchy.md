### Root
    * Provider
       * HashRouter
            * App

### App
    * AuthRoute
        * SplashPage - "/"
    * AuthRoute
        * UserForm
            * /signup
            * /login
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


    