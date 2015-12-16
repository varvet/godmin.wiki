- [Engine Installation](https://github.com/varvet/godmin#engine-installation)

- Add the `include Godmin::Authentication` module and `admin_user_class` method to the admin application controller:
```ruby
module Admin
  class ApplicationController < ActionController::Base
    include Godmin::ApplicationController
    include Godmin::Authentication

    def admin_user_class
      AdminUser
    end
  end
end
```
- Suppose you have `AdminUser` model set up with Devise in the main application, add the following class methods(`login_column`, `find_by_login`) in the `AdminUser` model:
```ruby
class AdminUser < ActiveRecord::Base
  devise :database_authenticatable
  class << self
    def login_column
      :email
    end

    def find_by_login(login)
      find_by(login_column => login)
    end
  end
end
```
- Add `SessionsController` and override the `create` action to validation password via `Devise`'s `valid_password?` method instead of [has_secure_password](https://github.com/varvet/godmin/blob/master/lib/godmin/authentication/user.rb#L7).

```ruby
module Admin
  class SessionsController < ApplicationController
    include Godmin::Authentication::SessionsController

    def create
      @admin_user = admin_user_class.find_by_login(admin_user_login)
      if @admin_user && @admin_user.valid_password?(admin_user_params[:password])
        session[:admin_user_id] = @admin_user.id
        redirect_to root_path, notice: t("godmin.sessions.signed_in")
      else
        redirect_to new_session_path, alert: t("godmin.sessions.failed_sign_in")
      end
    end

  end
end

```
**NOTE**: 

The model `AdminUser` based on `Devise` table structure, so please don't add the reference `includes Godmin::Authentication::User` to it, that will be raised `password_digest` error. more details see [here](https://github.com/varvet/godmin/blob/master/lib/godmin/authentichttps://github.com/varvet/godmin/wiki/How-to-integration-authentication-with-Devise/_edit#ation/user.rb#L7).

Because `godmin` added the [before_action](https://github.com/varvet/godmin/blob/master/lib/godmin/authentication.rb#L9) for admin section by default, So admin section is now authenticated using Devise.