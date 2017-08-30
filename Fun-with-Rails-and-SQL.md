# Coming from a traditional development background into Ruby on Rails...

Difference between 

https://apidock.com/rails/Object/try


[3:27] 
https://stackoverflow.com/questions/26655032/try-vs-performance#26659608

stackoverflow.com
.Try vs && performance
Suppose I have an incoming value from a SQL query, like so: grok = Foo.select(:foo_attr1, :foo_attr2).first foo_attr2 is a nullable field. 


Now suppose I need to do stuff to the output if it exist...


I started writing ruby code that looks like a mix of all the languages I know, Java, C, C++...

And end up doing stuff like this...

    @account.comments.length 

Hey cool... comment is an object, I can ask it its length, but no...

length is not defined on Active Record, but it still works so it loads all the records then calls the length on the collection.

Welcome to Rails, what are these new methods?

## Update Attributes vs save
update_attributes vs save, update_attributes only updates the attributes in attribute_accessible, does not allow for mass assignment
If there are attributes that are missing you need to do save for those attributes separately

## Blank?
An object is blank if it's false, empty, or a whitespace string. For example, false, '', ' ', nil, [], and {} are all blank.

## Flat map
http://apidock.com/ruby/Enumerable/flat_map
returns an array
    a.flat_map(&b) works exactly like a.map(&b).flatten!(1)

* http://apidock.com/ruby/Enumerable/inject

* https://robots.thoughtbot.com/derive-inject-for-a-better-understanding

## How about association extensions?

Take advantage of active record associations 
    `class Item < ActiveRecord::Base`
    `has_many :orders do`
      `def for_user(user_id)`
            `where(user_id: user_id)`
         `end`
      `end`
    `end`


Item.first.orders.for_user(current_user)

proxy_association.owner returns the object that the association is a part of. proxy_association.reflection returns the reflection object that describes the association. proxy_association.target returns the associated object for belongs_to or has_one, or the collection of associated objects for has_many or has_and_belongs_to_many.

From: http://guides.rubyonrails.org/association_basics.html#association-extensions
Also included in Rails Antipatterns - Best Practice Ruby on Rails Refactoring, Chad Pytel & Tammer Saleh

## Adjusting datetime
 adjusted_datetime = (datetime_from_form.to_time - n.hours).to_datetime

## 11.1 Optimistic Locking

Optimistic locking allows multiple users to access the same record for edits, and assumes a minimum of conflicts with the data. It does this by checking whether another process has made changes to a record since it was opened. An ActiveRecord::StaleObjectError exception is thrown if that has occurred and the update is ignored.
from: http://guides.rubyonrails.org/active_record_querying.html
http://railscasts.com/episodes/109-tracking-attribute-changes

## Bootstrapping data with erb
window.people = <%= @people.to_json %>;


## Lessons learned from CodeClimate
Use `find` instead of `select.first`.
This cop is used to identify usages of select.first, select.last, find_all.first, and find_all.last and change them to use detect instead.

Example:

  # bad
  [].select { |item| true }.first
  [].select { |item| true }.last
  [].find_all { |item| true }.first
  [].find_all { |item| true }.last

  # good
  [].detect { |item| true }
  [].reverse.detect { |item| true }


More on using symbols in ruby array methods
https://www.sitepoint.com/guide-ruby-collections-part-arrays/

Funkiness with rubocop
https://github.com/bbatsov/rubocop/issues/376
https://github.com/bbatsov/rubocop/blob/master/config/default.yml

Github ruby syntax style guide:
https://github.com/styleguide/ruby/syntax


  [11] pry(main)> d.route.tasks.group(:status).count
    Route Load (0.3ms)  SELECT `routes`.* FROM `routes` WHERE `routes`.`type` IN ('Route') AND `routes`.`id` = 138782 LIMIT 1
    ConveyanceType Load (0.2ms)  SELECT `conveyance_types`.* FROM `conveyance_types` WHERE `conveyance_types`.`id` = 1 LIMIT 1
    BaseTransport Load (0.4ms)  SELECT `deliveries`.* FROM `deliveries` WHERE `deliveries`.`route_id` = 138782
     (0.5ms)  SELECT COUNT(*) AS count_all, status AS status FROM `tasks` WHERE `tasks`.`taskable_id` IN (501913, 501914) AND `tasks`.`taskable_type` = 'BaseTransport' GROUP BY status
  => {"assigned"=>7, "canceled"=>1}


  [10] pry(main)> d.tasks.group(:status).count
     (0.6ms)  SELECT COUNT(*) AS count_all, status AS status FROM `tasks` WHERE `tasks`.`taskable_id` = 501914 AND `tasks`.`taskable_type` = 'BaseTransport' GROUP BY status
  => {"assigned"=>3, "canceled"=>1}

d.route.tasks.includes(:conveyance_types).group(:status).count

reduces the query by grabbing conveyance type up front.

Fun with MYSQL interpretation of nils in uniqueness:

https://bugs.mysql.com/bug.php?id=17825

OK I see from that bug (http://bugs.mysql.com/bug.php?id=25544) that because in MySQL NULL != NULL (SELECT NULL = NULL   return NULL)

But is this in SQL standard or is there any other reason why null isn't null. IN programming languages null == null gives me true. Why is this behavior different in database?

```
    create table tb (
      a int,
      b int,
      c int,
      unique index (a,b,c)
    );
```

```
insert into tb(a,b,c) values (null,null,null); -- ok
insert into tb(a,b,c) values (null,null,null); -- still ok
insert into tb(a,b,c) values (null,null,null); -- still ok
insert into tb(a,b,c) values (1,null,null); -- ok
insert into tb(a,b,c) values (1,2,null); -- ok
insert into tb(a,b,c) values (1,2,3); -- ok
insert into tb(a,b,c) values (1,null,null); -- SHOULD FAIL, BUT DOESN'T
insert into tb(a,b,c) values (1,2,null); -- SHOULD FAIL, BUT DOESN'T
insert into tb(a,b,c) values (1,null,1); -- ok
insert into tb(a,b,c) values (1,null,1); -- SHOULD FAIL, BUT DOESN'T
insert into tb(a,b,c) values (1,2,3); -- fails correctly

```

Recommended Ruby function definition:

`def method_operates_on_subject(subject:, kw_args:)`

First, specify the subject the function is operating on, followed by keyword args.

Keyword args are fancy, if you specify a first argument, this one is stripped out of the rest of the kw_args specified in the second argument with **kw_args.

https://www.codeproject.com/Articles/33052/Visual-Representation-of-SQL-Joins

Developing a deeper understanding of Rails:
What is the difference between rails console and bundle console:
https://stackoverflow.com/questions/26999901/what-is-the-difference-between-rails-console-and-bundle-console/26999993#26999993

When to load, autoload, require:
https://stackoverflow.com/questions/804297/when-to-use-require-load-or-autoload-in-ruby#804698

Autoload is alive in Rails 5:
http://api.rubyonrails.org/classes/ActiveSupport/Autoload.html

http://urbanautomaton.com/blog/2013/08/27/rails-autoloading-hell/

More blogs on Rails:
* Hey look now upgrading Rails versions is a service you can pay for:
https://www.upgraderails.com/ 
(upgrade Rails while you sleep)
https://hint.io/blog/freebies/RailsUpgradesForFounders.pdf?__s=wbpzo1skvemfpqpn5rhx

* http://ryanbigg.com/2017/06/current-considered-harmful
https://softwareengineering.stackexchange.com/questions/148108/why-is-global-state-so-evil

* https://stackoverflow.com/questions/7896298/safety-of-thread-current-usage-in-rails/8291218#8291218

* https://labs.contactually.com/adding-read-replicas-in-a-production-ruby-on-rails-system-with-zero-downtime-using-makara-be1d004654b0

* https://appfolio-engineering.squarespace.com/appfolio-engineering/2017/6/11/a-story-of-engineering-passion-and-ruby-hash-tables

* https://engineering.musefind.com/build-your-first-server-side-rendered-react-app-with-rails-f1b43aa97723

* https://blog.faodailtechnology.com/step-by-step-guide-to-consuming-webhooks-with-rails-application-3952acf15832

* https://www.dependable.io/?utm_content=56100419&utm_medium=social&utm_source=linkedin

* The LinkedIn Rails community is actually alive and well with lots of Good resources:
https://www.linkedin.com/groups/62218/62218-6281041611380088834

* Studying Rails interview questions is helpful to keep up with the Rails gotchas 
http://www.vaarthas.com/ruby-on-rail-interview-questions/

* I think Implementing Elastic Search in Rails should be easy, this is something I would like to try
http://www.agiratech.com/elasticsearch-percolator-query-implementation-in-ruby/

* Fat active record models 
http://blog.codeclimate.com/blog/2012/10/17/7-ways-to-decompose-fat-activerecord-models/

* There are different web servers backing Rails 
http://www.bacancytechnology.com/blog/comparison-of-ruby-web-servers

* http://blog.honeybadger.io/common-rails-idioms-that-kill-database-performance/?utm_source=twitter&utm_medium=social&utm_campaign=blogpost

* Redis
https://blog.faodailtechnology.com/getting-started-with-redis-i-ed55578f36d1

* Hidden Cost Queries in Rails - this is such a big one
https://alexcastano.com/the-hidden-cost-of-the-invisible-queries-in-rails/

* The Hydra of N+1 queries
https://evilmartians.com/chronicles/fighting-the-hydra-of-n-plus-one-queries

