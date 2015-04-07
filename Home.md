```
irb(main):006:0* g = Group.new(name: "hoge2")
=> #<Group id: nil, name: "hoge2", created_at: nil, updated_at: nil>
irb(main):007:0> g.save
   (0.1ms)  begin transaction
  SQL (0.3ms)  INSERT INTO "groups" ("created_at", "name", "updated_at") VALUES (?, ?, ?)  [["created_at", "2015-04-07 08:45:17.093317"], ["name", "hoge2"], ["updated_at", "2015-04-07 08:45:17.093317"]]
   (5.2ms)  commit transaction
=> true
irb(main):008:0> g.owner_users
  User Load (0.2ms)  SELECT "users".* FROM "users" INNER JOIN "groups_users" ON "users"."id" = "groups_users"."owner_id" WHERE "groups_users"."group_id" = ?  [["group_id", 1]]
=> #<ActiveRecord::Associations::CollectionProxy []>
irb(main):009:0> 
irb(main):010:0* 
irb(main):011:0* u = User.new(name: "1")
=> #<User id: nil, name: "1", created_at: nil, updated_at: nil>
irb(main):012:0> u.save
   (0.1ms)  begin transaction
  SQL (0.2ms)  INSERT INTO "users" ("created_at", "name", "updated_at") VALUES (?, ?, ?)  [["created_at", "2015-04-07 08:46:01.411111"], ["name", "1"], ["updated_at", "2015-04-07 08:46:01.411111"]]
   (5.7ms)  commit transaction
=> true
irb(main):013:0> 
irb(main):014:0* 
irb(main):015:0* u
=> #<User id: 1, name: "1", created_at: "2015-04-07 08:46:01", updated_at: "2015-04-07 08:46:01">
irb(main):016:0> 
irb(main):017:0* 
irb(main):018:0* g.owner_users << u
   (0.1ms)  begin transaction
  SQL (0.2ms)  INSERT INTO "groups_users" ("created_at", "group_id", "owner_id", "updated_at") VALUES (?, ?, ?, ?)  [["created_at", "2015-04-07 08:46:13.775795"], ["group_id", 1], ["owner_id", 1], ["updated_at", "2015-04-07 08:46:13.775795"]]
   (5.3ms)  commit transaction
=> #<ActiveRecord::Associations::CollectionProxy [#<User id: 1, name: "1", created_at: "2015-04-07 08:46:01", updated_at: "2015-04-07 08:46:01">]>
irb(main):019:0> g
=> #<Group id: 1, name: "hoge2", created_at: "2015-04-07 08:45:17", updated_at: "2015-04-07 08:45:17">
irb(main):020:0> 
irb(main):021:0* g.owner_users
=> #<ActiveRecord::Associations::CollectionProxy [#<User id: 1, name: "1", created_at: "2015-04-07 08:46:01", updated_at: "2015-04-07 08:46:01">]>
irb(main):022:0> 
irb(main):023:0* 
irb(main):024:0* g.member_users
  User Load (0.2ms)  SELECT "users".* FROM "users" INNER JOIN "groups_users" ON "users"."id" = "groups_users"."member_id" WHERE "groups_users"."group_id" = ?  [["group_id", 1]]
=> #<ActiveRecord::Associations::CollectionProxy []>
irb(main):025:0> 
irb(main):026:0* u = User.new(name: "2")
=> #<User id: nil, name: "2", created_at: nil, updated_at: nil>
irb(main):027:0> u.save
   (0.1ms)  begin transaction
  SQL (0.1ms)  INSERT INTO "users" ("created_at", "name", "updated_at") VALUES (?, ?, ?)  [["created_at", "2015-04-07 08:46:47.218920"], ["name", "2"], ["updated_at", "2015-04-07 08:46:47.218920"]]
   (6.6ms)  commit transaction
=> true
irb(main):028:0> 
irb(main):029:0* 
irb(main):030:0* g.member_users << u
   (0.1ms)  begin transaction
  SQL (0.2ms)  INSERT INTO "groups_users" ("created_at", "group_id", "member_id", "updated_at") VALUES (?, ?, ?, ?)  [["created_at", "2015-04-07 08:46:53.214625"], ["group_id", 1], ["member_id", 2], ["updated_at", "2015-04-07 08:46:53.214625"]]
   (2.1ms)  commit transaction
=> #<ActiveRecord::Associations::CollectionProxy [#<User id: 2, name: "2", created_at: "2015-04-07 08:46:47", updated_at: "2015-04-07 08:46:47">]>
irb(main):031:0> 
irb(main):032:0* 
irb(main):033:0* g.member_users
=> #<ActiveRecord::Associations::CollectionProxy [#<User id: 2, name: "2", created_at: "2015-04-07 08:46:47", updated_at: "2015-04-07 08:46:47">]>
irb(main):034:0> 
irb(main):035:0* 
irb(main):036:0* g.owner_users
=> #<ActiveRecord::Associations::CollectionProxy [#<User id: 1, name: "1", created_at: "2015-04-07 08:46:01", updated_at: "2015-04-07 08:46:01">]
```
