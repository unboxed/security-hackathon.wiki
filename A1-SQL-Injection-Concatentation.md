# Description

Injection flaws, such as SQL, OS, and LDAP injection, occur when untrusted data is sent to an interpreter as part of a command or query. The attacker’s hostile data can trick the interpreter into executing unintended commands or accessing unauthorized data.

# Bug

This example of SQL Injection also happens to be a form of Insecure Direct Object Reference since it uses user-supplied input to determine the user's profile to update. However, we will discuss the SQL query being used and why it is vulnerable.

Within app/controllers/users_controller.rb

```ruby
  def update
    message = false

    user = User.where("id = '#{params[:user][:id]}'")[0]

    if user
      user.update_attributes(user_params_without_password)
      if params[:user][:password].present? && (params[:user][:password] == params[:user][:password_confirmation])
        user.password = params[:user][:password]
      end
      message = true if user.save!
      respond_to do |format|
        format.html { redirect_to user_account_settings_path(user_id: current_user.id) }
        format.json { render json: {msg: message ? "success" : "false "} }
      end
    else
      flash[:error] = "Could not update user!"
      redirect_to user_account_settings_path(user_id: current_user.id)
    end
  end
```

# Attack
## Learn how to manipulate params

You will need to use an intercepting proxy or otherwise modify the request prior to it being received by the application. 

Some suggestions for apps you can use: 
1. Postman - this has a visual interface. [Download here](https://www.getpostman.com/apps)
2. mitmproxy - this is a terminal based tool. [Download here](https://mitmproxy.org/)

### Login as a regular user

Username: `ken@metacorp.com`

Password: `citrusblend`

These credentials are for a regular user. We're going to attempt to update the password to the admin user instead of our user by looking up a user with the `admin` column set to true. 

Take a look again at how we look up the user in `app/controllers/users_controller.rb`. Could we insert something in `User.where("id = '#{params[:user][:id]}'")[0]` to retrieve a user with the `admin` column set to 't'? (t for true). 

### Modify the request

Browse to "Account Settings" (top right, drop-down). Once at the account settings page, type in passwords, and click submit. Now modify the request from:

    POST /users/5.json HTTP/1.1
    Host: hackathon.dev
    User-Agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10.8; rv:19.0) Gecko/20100101 Firefox/19.0
    Accept: */*
    Accept-Language: en-US,en;q=0.5
    Accept-Encoding: gzip, deflate
    Content-Type: application/x-www-form-urlencoded; charset=UTF-8
    X-Requested-With: XMLHttpRequest
    Referer: http://hackathon.dev/users/5/account_settings
    Content-Length: 294
    Cookie: _securityhackathon_session=[redacted]
    Connection: keep-alive
    Pragma: no-cache
    Cache-Control: no-cache
    
    utf8=✓&_method=put&authenticity_token=GXhLKKhfBXdFx5i6iqHEd5E32Kebn1+G35eA87RW1tU=&user[user_id]=5&user[email]=ken@metacorp.com&user[first_name]=Ken&user[last_name]=Johnson&user[password]=testtest&user[password_confirmation]=testtest

Once we intercept this request, we can modify the `user[user_id]=5` part to check for admin = 't' as well. 

Look up the OR clause for SQL: https://www.w3schools.com/sql/trysql.asp?filename=trysql_select_where_or

Look up SQL injection to see what the syntax would look like: https://www.w3schools.com/sql/sql_injection.asp

# Close the gap

How should we fix the original flawed code so that we plug this hole for good? 

## Meet parametrized queries 

Parameterized queries separate the SQL Query from the dynamic and often untrusted data. You could replace the string interpolated value with the following query and effectively separate the query from untrusted data:

```ruby 
  User.where("id = ?", params[:user][:user_id]).first
```

Or more idiomatically in Rails:

```ruby
  User.find(id: params[:user][:user_id])
```