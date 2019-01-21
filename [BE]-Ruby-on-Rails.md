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