# Description

ActiveRecord provides a useful tool for it's Models called a scope. In the words of the documentation:

>"Scoping allows you to specify commonly-used queries which can be referenced as method calls on the association objects or models."

This means that we can call a scope as a method and that the scope can be used for common queries such as where and join. Developers must be careful not to interpolate or concatenate user input into these scope calls as this can lead to SQL Injection. This is a common mistake made and can have serious consequences.

# Bug

Within app/models/analytics.rb:

```ruby
class Analytics < ActiveRecord::Base
  attr_accessible :ip_address, :referrer, :user_agent

  scope :hits_by_ip, ->(ip,col="*") { select("#{col}").where(:ip_address => ip).order("id DESC")}

  def self.count_by_col(col)
    calculate(:count, col)
  end
```

Additionally, within app/controllers/admin_controller.rb:

```ruby
def check_field
  params[:field].nil? ? "*" : params[:field].map {|k,v| k }.join(",")
end 

def check_ip(fields)
  params[:ip] ? Analytics.hits_by_ip(params[:ip], fields) : Analytics.all
end

def analytics
  fields = check_field
  @analytics = check_ip(fields)
  render "layouts/admin/_analytics"
end 
```

Within the controller we call the method hits_by_ip. This method is actually a scope as highlighted (above) in the Analytics model. The field object, defined within the controller, represents user-input that is intended to control the column returned by the SQL query. The field object represents the HTTP Request's parameter key. So this means we can control at least a portion of the query. Due to the fact that this input is used as an interpolated value within the query string, we have control over a larger portion of the query.

# Attack

As in the previous section, you will need to use an intercepting proxy tool or otherwise modify the request prior to it being received by the application. Your goal will be to obtain sensitive values from the database - specifically the md5 hashed password of our administrative account.

To get started, login as a **non**-admin user (otherwise, whats the point?). Now, navigate to the analytics page:

[http://localhost:3000/admin/1/analytics](http://localhost:3000/admin/1/analytics)

Type `127.0.0.1` or `::1` into the `Search by IP` field. Click the `User Agent` box, as well.

Click enter and initiate the request. Catch and modify the request in your intercepting proxy. 

## group_concat

Here's where it gets interesting! You're going to have to mess with the paramters again, this time to extract all of the data in the `password` column. You can restrict the query to give you only the password for those with `admin = 't'`.

Look up group_concat and how to use it: https://docs.data.world/documentation/sql/reference/aggregations/group_concat.html

Look at changing the `&field%5Buser_agent%5D=` part in the intercepted request. 

# Close the gap

To resolve this issue, do not interpolate user-provided input into SQL queries. However, it is always a good idea to create a whitelist of acceptable values when writing any code that is intended to be powerful and very flexible but that also leverages user-input to make these potentially security-impacting decisions. Within the Analytics model, we have a method called parse_field:

```ruby
  def self.parse_field(field)
   valid_fields = ["ip_address", "referrer", "user_agent"]
 
   if valid_fields.include?(field)
     field
   else
     "1"
   end
  end
```

When used properly, this method prevents anything that does not match those items in the valid_fields array from reaching the SQL query. For example, within the admin controller we can prevent anything that does not match that white-list from inclusion into the query by doing the following:

```ruby
  def check_field
    params[:field].nil? ? "*" : params[:field].map {|k,v| Analytics.parse_field(k) }.join(",")
  end 

  def check_ip(fields)
    params[:ip] ? Analytics.hits_by_ip(params[:ip], fields) : Analytics.all
  end  

  def analytics
    fields = check_fields
    @analytics = check_ip(fields)
    render "layouts/admin/_analytics"
  end
```

Effectively, we've changed any malicious data provided by the user into the number '1' by leveraging the above code.

