# Rails

## ActiveRecord

`has_many`, `belongs_to`, etc. as well as `validates` always go in one single line (add a rubocop ignore to those)

### Scopes

Scopes must always be prefixed with `scope_`

```ruby
# BAD
scope :unconsumed, -> { where(consumed_at: nil) }

# GOOD
scope :scope_unconsumed, -> { where(consumed_at: nil) }
```

Look for Scopes before writing raw ActiveRecord in Controllers

```ruby
# BAD — raw ActiveRecord in controller
::Commander.where(company_id: current_company.id)
           .with_flag_scope(::Flag.employee)
           .order(:name)

# GOOD — named scopes on the model
::Commander.in_company_scope(current_company)
           .with_employee_flag_scope
           .sorted_scope
```

## Controllers

Sort methods in this order:

- First CRUD methods (index, show, etc. as Rubocop suggests)
- If, say, an `index` action outsource-calls methods like `index_html` and `index_json` then those come FIRST among private methods.
- Then methods used by `before_action` (in that order) e.g. `def find_user`
- Then `def scope` (if needed)
- Then any other private methods (convenience helpers)
- At last `def permitted_attributes` and/or `def user_params` (where user is the model handled by this controller)
