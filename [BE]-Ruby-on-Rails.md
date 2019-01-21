## backend: rails tips
Use `find_by`  (over find) because it throws, or even better `.where` because less DB requests.
## rake
rake db:rollback
## backend: rails console 
rails c
rails console -> User.create
BotTopic.create({name: "name", category: "Theme"})
BotTopic.all
BotTopic.where(id:  3)lo
BotTopic.where({id: "efae78d4-2d1f-464d-8983-96c23bed73a6", name: "name"})
`ap BotTopic`
o = OwnerIdentity.first
c = Bot.new({"name"=>"ddss", "description"=>"wfwrw", "public"=>true, "private_data"=>false, "bot_topic_links_attributes"=>[{:bot_topic_id=>"cf8c371e-6dd3-475b-a1a6-57d7305ee78d"}], owner: o})
c.save!

curl http://0.0.0.0:2999/v1/bot_topics ! don't forget version
## backend: rails utils
rails g migration
rails g model ; in model no need for ppty def

## backend: test
always run test migrations before running tests
rake db:migrate RAILS_ENV=test

## snippets
2.5.1 :001 > require 'hirb'
 => false
2.5.1 :002 > Hirb.enable
 => true
2.5.1 :003 > BotTopic.all


## ruby/rails
do..end = {}
ruby doc:   ::readlines = class method vs #readlines = instance method
should we manually close the stream or is garbage collection OK
create a gem: use the CLI `bundle gem ex02`
bundle install
rake test: to run tests
Prefer find instead of select[0]
hash callback function:
state = data_as_hash.find { |state_name, v| v[:capital] == capital}
  state? state[0] : nil

new rails app: rails new acme
to specify rails version : `rails _4.2.7_ new acme`

## sql
autoincrements must not be provided as args
when supplying less arguments, need to specifiy which ones:
insert into clock_watch (year, month, hour, min, sec, race, name) values (2018, 03, 03, 03, 03, 04, "#{name_1}")
!!!! use str quotes around str: in ruby "('#{dt.to_s}')"
!!! no chained statements
SELECT r_id from race ORDER BY r_id DESC LIMIT 1
delete a row: $db.execute('DELETE FROM clock_watch ORDER BY ts_id DESC LIMIT 1')
deleta ll rows: $db.execute('DELETE FROM clock_watch')

`*` means all X (X=rows, tables, ...)
SELECT col FROM table 
SELECT count(1) FROM sqlitemaster WHERE type=table
`*` vs nothing ? select * vs select nothing
delete last record: DELETE FROM clock_watch ORDER BY ts_id DESC LIMIT 1