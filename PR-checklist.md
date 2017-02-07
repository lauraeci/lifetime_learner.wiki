Before submitting a PR make sure you've checked the following:

### Did you squash for too many commits?
Squashing with SourceTree
https://www.youtube.com/watch?v=mBCJCuU3p7I

* git lg
* git rebase -i HEAD~6
* git push --force

Mark 'reword' on the first one and squash on all the others.

Don't pull from dev until the end (otherwise, rebase/squashing is a pain)

### Did you double check your Validations?

http://apidock.com/rails/ActiveModel/Validations/ClassMethods/validates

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
10: {} scope validations using options within the {}.  
Example: `validates :email, format: { with: /\A([^@\s]+)@((?:[-a-z0-9]+\.)+[a-z]{2,})\z/i, on: :create }`
runs format only on create.

### Did you leave any extra code?

### Expected Behavior
### Actual Behavior
### Steps to reproduce the behavior

Fixes #

Changes proposed in this Pull Request

Ensure the PR description clearly describes the problem and solution. Include the relevant issue number if applicable.

Before submitting, please read the Contributing to Ruby on Rails guide to know more about coding conventions and benchmarks.

#### What's this PR do?
#### Where should the reviewer start?
#### How should this be manually tested?
#### Any background context you want to provide?
#### What are the relevant tickets?
#### Screenshots (if appropriate)
#### Questions:
- Is there a blog post?
- Does the knowledge base need an update?
- Does this add new (Python) dependencies which need to be added to chef?

https://quickleft.com/blog/pull-request-templates-make-code-review-easier/

### Did you forget to commit any code?

### Did you accidently commit space changes?

### Are there any schema changes that might cause issues that need to be separated out?

### Are there accidental schema changes?

### Is there any environment specific code that needs to be tested?  Settings in prod for example?

Other considerations:
Does the api response need to be translated?
Does the api response potentially give attackers information they shouldn't get, example: tells them when a user email exists.

Check schema migrations syntax:

`if index_exists? :<table_name>, [:<column_1>, :<column_2>], name: '<name>'`

Make sure indexes are removed or created properly after migration.


