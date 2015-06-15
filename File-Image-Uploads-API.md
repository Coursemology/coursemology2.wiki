# File / Image Uploads API
Coursemology uses carrierwave to handle file/image uploads
This page shows how to use file/image uploads framework

*****

## ActsAsAttachable Framework for File uploads
This section describes how to implement a module that supports file uploads.

Inside your models:

```ruby
class Material
  acts_as_attachable
end
```
Inside your controller:

```ruby
class MaterialsController < ActionController::Base
  load_and_authorize_resource :material
  # Accepts attachments in controller
  # Note that this function works together with load_and_authorize_resource, so must be placed after it. 
  accepts_attachments

  # permits required params in your strong parameters
  def material_params
     params.require(:material).permit(:name, :description, attachments_params)
  end
end
```

Final step, in views:
```ruby
= simple_form_for @material
  = f.input :name
  = f.input :description
  = f.attachments  # This line will let your material's attachments being showed in views
  = f.submit
```



