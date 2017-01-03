Edit config file at: `/home/nhancao/Softs/ejabberd-16.12/conf/ejabberd.yml`
```
mod_offline_push: {}
```

Place mod_offline_push.erl file in src
```erl
-module(mod_offline_push).

-behaviour(gen_mod).

-include("ejabberd.hrl").
%% Required by ?INFO_MSG macros
-include("logger.hrl").
%% ejabberd functions for JID manipulation called jlib.
-include("jlib.hrl").

%% gen_mod API callbacks
-export([start/2, stop/1, create_push_message/3]).

start(_Host, _Opts) ->
    ?INFO_MSG("Module Started", []),
    ejabberd_hooks:add(offline_message_hook, _Host, ?MODULE, create_push_message, 50).

stop(_Host) ->
    ?INFO_MSG("Stop Method of the Module Called", []),
    ejabberd_hooks:delete(offline_message_hook, _Host, ?MODULE, create_push_message, 50).

create_push_message(_From, _To, Packet) ->
    ?INFO_MSG("create_push_message",[]),
    
    El = xmpp:encode(Packet),
    Sender = parse_string(jid:to_string(jid:tolower(_From))),
    Receiver = parse_string(jid:to_string(jid:tolower(_To))),
    Body = parse_string(fxml:get_subtag_cdata(El, <<"body">>)),
    XML = parse_string(fxml:element_to_binary(El)),

    ?INFO_MSG("create_push_message Sender ~p Receiver ~p~n", [Sender, Receiver]),    

    post_push_message(Sender, Receiver, Body, XML).

post_push_message(Sender, Receiver, Body, XML) ->
    ?INFO_MSG("Posting From ~p To ~p Body ~p XML ~p~n",[Sender, Receiver, Body, XML]),

    httpc:request(post, {"http://local.beesightsoft.com:7012/notification", [], "application/x-www-form-urlencoded", 
        lists:concat(["From=", Sender,"&To=", Receiver,"&Body=", Body, "&XML=", XML])}, [], []),
    
    ?INFO_MSG("Push Sent.", []).

parse_string(Input) ->
    R = lists:flatten(io_lib:format("~p",[Input])),
    string:substr(R,4,string:len(R)-6).
```

Compile:
```
cd /home/nhancao/Projects/ejabberd
make

sudo cp /home/nhancao/Projects/ejabberd/ebin/mod_offline_push.beam /home/nhancao/Softs/ejabberd-16.12/lib/ejabberd-16.12/ebin/

xmpp.restart

```

where: xmpp.restart is alias declare in .bash_aliases
```
alias xmpp.start='/home/nhancao/Softs/ejabberd-16.12/bin/start'
alias xmpp.stop='/home/nhancao/Softs/ejabberd-16.12/bin/stop'
alias xmpp.restart='xmpp.stop && xmpp.start'
```