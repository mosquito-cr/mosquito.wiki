Redis and Mosquito can only store task parameters in string form, but Mosquito knows how to serialize and de-serialize most of the Crystal primitives.

In order to teach Mosquito how to serialize and de-serialize custom classes, define a method pair which handles the transformations and include it in the Job definition. A simple example:

```crystal
class SpecialtyObject
  property name : String
  property value : Int32
end

class MyJob < Mosquito::QueuedJob
  params specialty_object : SpecialtyObject

  def perform
    # ...
  end

  def serialize_specialty_object(specialty : SpecialtyObject) : String
    "#{specialty.name}=#{specialty.value}"
  end

  def deserialize_specialty_object(raw : String) : SpecialtyObject
    specialty = SpecialtyObject.new
    parts = raw.split "="
    specialty.name = parts.first
    specialty.value = parts.last
  end
end
```

***

## ORM Serializers

Using an ORM with potentially many classes makes the above steps monotonous and full of boilerplate code. Mosquito provides [modules which can be included](https://github.com/robacarp/mosquito/tree/master/src/mosquito/serializers) to make this task easier. 

### Example: Granite

```crystal
class SendEmailJob < Mosquito::QueuedJob
  include Mosquito::Serializers::Granite
  serialize_granite_model User

  param model : User

  def perform
    # ... 
  end
end
```