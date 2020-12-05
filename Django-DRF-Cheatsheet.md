Several more complicated topics described as per-section below.

## Updating nested field (nested serializer)
How does DRF handle update request like PATCH/PUT when the parent object has relational, nested fields? This also implies that the parent object's serializer contains other object's serializer, which is also what we mean by "nested serializer".

By looking at several examples, like [on SO](https://stackoverflow.com/questions/60258388/how-to-update-multiple-objects-in-django-rest-framework), or [this post](https://riptutorial.com/django-rest-framework/example/25521/updatable-nested-serializers), there seems no way DRF is doing update for us. The latter post even states: 

> Nested serializers by default don't support create and update

So we can probably assume that nested serializer supports GET, where it will return the full parent object with all children, relational field object embedded. But, when it's a PATCH/PUT that involves update, the parent serializer does not update them out of the box (not sure, however).

The dominant way people is doing is, pop out the validated client data, use it, and update the nested fields manually. An important part like [this post](https://riptutorial.com/django-rest-framework/example/25521/updatable-nested-serializers) mentioned is to pop out the nested field data, so that DRF does not process on them while we still want to reuse DRF for the rest of the updates (like other non-relational fields on parent object)

## Lifecycle (control flow) of DRF

Refer & credit to this [SO answer](https://stackoverflow.com/a/31833300/9814131) for clarifying the control flow.

### Step 1: View Dispatch

The viewset calls `dispatch`, which in turn checks if there's corresponding method on the viewset class. It all works in lower case. e.g., GET method request will find a `def get()`, which by default is already there. Same for POST.

However for other methods, like `PATCH`, etc, you'll have to add the method `def patch()` yourself on the viewset class. Otherwise you'll get 405 method not allowed.

### Step 2: View HTTP Method Handler

- HTTP POST method -> calls `create()`
- HTTP PUT method -> calls `update()`
- HTTP PATCH method -> you can call `partial_update()` -> in turns call `update(partial=True)`

#### View `update()`
DRF does not implement update behavior for `ListSerializer`, so below only applies to not `many` serializer case. However, for each steps below, we include what you should do if you want to implement and customize `update()` behavior for `ListSerializer`. You'll overwrite `def update()` on your serializer class, and perhaps checking if `request.data` is a list, then run your custom update logic.

1. Gets instance (`QuerySet`) in db, it simply calls `self.get_object()`.
    - For `ListSerializer`, you can use `self.get_queryset().filter(uuid__in=your_uuid_list)` to get the instances.
1. Create serializer instance - `serializer(instance, data=request.data, partial=partial)`
    - For `ListSerializer`, do `serializer(instance, data=request.data, partial=partial, many=True)`
1. Run validation - call `serializer.is_valid(raise_exception=True)`, then jump to **Step 3** below.
    - For `ListSerializer`, no change needed
1. Ready to commit to database - run `self.perform_update(serializer)`, jump to **Step 4** below.
    - For `ListSerializer`, no change needed
1. Response data back to client - `return Response(serializer.data)`
    - For `ListSerializer`, no change needed


### Step 3: Validation
Calling `serializer.is_valid()` will call the methods below on the serializer class. To customize, add these methods and customize them on the serializer class.
#### [Object-level validation](https://www.django-rest-framework.org/api-guide/serializers/#object-level-validation)
`def validate(self, parent_object) -> parent_object`

To setup validation error, simply raise the exception `serializers.ValidationError`.

#### [Field-level validation](https://www.django-rest-framework.org/api-guide/serializers/#field-level-validation)
`def validate_${field_name}(self, attrs) -> attrs`

#### Write your own Validators
Only do this if you want to reuse validation logic.

### Step 4: Commit to Database (Not applicable for `GET` method)
If you come from update operations (PUT/PATCH), will can `perform_update()` on viewset class.

#### `perform_update()`
1. (`many=False`) It simply calls `serializer.save()`; you can overwrite attributes by passing kwargs e.g., `.save(user=enforced_user_object)`.