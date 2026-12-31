# Facebook Connect sign-in for Django admin

This example used `django-social-auth` to sign in to Django admin with Facebook Connect. The setup below reflects the provider and library versions available at the time.

*Historical sign-in example, 2012.*

## Original setup

- Create a virtual environment with `virtualenv django-social-auth-facebook`.
- Activate the virtual environment.
- Install the original dependencies with `pip install -r requirements.txt`. The MySQL driver is optional.
- The demo used the [Facebook Connect developer site](https://developers.facebook.com/apps) to register the app and set `FACEBOOK_APP_ID` and `FACEBOOK_API_SECRET`.

## Original configuration

The original demo supported `SOCIAL_AUTH_CREATE_USERS_AS_SUPER_ADMIN = True`. This grants administrator access to every new user. Keep it disabled.
