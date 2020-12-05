Several more complicated topics described as per-section below.

## Updating nested field (nested serializer)
How does DRF handle update request like PATCH/PUT when the parent object has relational, nested fields? This also implies that the parent object's serializer contains other object's serializer, which is also what we mean by "nested serializer".

By looking at several examples, like [on SO](https://stackoverflow.com/questions/60258388/how-to-update-multiple-objects-in-django-rest-framework), or [this post](https://riptutorial.com/django-rest-framework/example/25521/updatable-nested-serializers), there seems no way DRF is doing update for us. The latter post even states: 

> Nested serializers by default don't support create and update

So we can probably assume that nested serializer supports GET, where it will return the full parent object with all children, relational field object embedded. But, when it's a PATCH/PUT that involves update, the parent serializer does not update them out of the box (not sure, however).

The dominant way people is doing is, pop out the validated client data, use it, and update the nested fields manually. An important part like [this post](https://riptutorial.com/django-rest-framework/example/25521/updatable-nested-serializers) mentioned is to pop out the nested field data, so that DRF does not process on them while we still want to reuse DRF for the rest of the updates (like other non-relational fields on parent object)

## Lifecycle (control flow) of DRF
### Step ?: Validation
Calling `serializer.is_valid()` will call the methods below on the serializer class. To customize, add these methods and customize them on the serializer class.
#### [Object-level validation](https://www.django-rest-framework.org/api-guide/serializers/#object-level-validation)
`def validate(self, parent_object) -> parent_object`

To setup validation error, simply raise the exception `serializers.ValidationError`.

#### [Field-level validation](https://www.django-rest-framework.org/api-guide/serializers/#field-level-validation)
`def validate_${field_name}(self, attrs) -> attrs`

#### Write your own Validators
Only do this if you want to reuse validation logic.
