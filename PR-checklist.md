Before submitting a PR make sure you've checked the following:

### Did you squash for too many commits?

### Did you double check your Validations?
* Do they happen in the correct state?
1. specific: `if: :active?`
2. `uniqueness: true`
3. validate or validates
4. do they return the correct status or set the correct errors
5. do they need to check presence 
6. do they happen on all actions: or `on: :update` or `on: :create`
7. validates_with
8. allow_blank: true
9. allow_nil: true

### Did you leave any extra code?

### Did you forget to commit any code?

### Did you accidently commit space changes?

### Are there any schema changes that might cause issues that need to be separated out?

### Are there accidental schema changes?

### Is there any environment specific code that needs to be tested?  Settings in prod for example?


