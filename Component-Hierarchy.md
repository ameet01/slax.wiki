* Root
    * Provider
       * HashRouter
            * App

* App
    * AuthRoute
        * SplashPage
        * /
    * AuthRoute
        * UserForm
        * /signup
        * /login
    * ProtectedRoute
        * MainContainer
        * /channels/:id

* SplashPage
    * Header
    * SessionButtonContainer
    * Footer

* MainContainer
    * NavLeft Component
    * Route: MainView
        * /channels/:id

* MainView
    * MainHeaderContainer
    * MainChatContainer
        * ChatList
        * ChatSideBar

* NavLeft
    * HeaderContainer
    * ChannelListContainer
        * NewChannelForm
    * DirectMessageContainer
        * NewDMForm
    * AboutMe

    