Welcome to the nc-ejabberd-extra wiki!

# Packet parser Ejabberd 16.12
Original Packet:

> Packet {message,<<"33">>,chat,<<"en">>,undefined,{jid,<<"test">>,<<"nhancv.com">>,<<"cc02b4bf-a959-4a79-9afe-4ed401b28561">>,<<"test">>,<<"nhancv.com">>,<<"cc02b4bf-a959-4a79-9afe-4ed401b28561">>},[],[{text,<<>>,<<"test offline">>}],<<"abf1c3ee-90e1-47fb-8225-5e4680434f66">>,[],#{}}

Process:
- Encode to xmlel
```
El = xmpp:encode(Packet),
```

Result: 
```
El = {xmlel,<<"message">>,[{<<"xml:lang">>,<<"en">>},{<<"to">>,<<"test@nhancv.com">>},{<<"type">>,<<"chat">>},{<<"id">>,<<"449">>},{<<"xmlns">>,<<"jabber:client">>}],[{xmlel,<<"body">>,[],[{xmlcdata,<<"87a8s7df8s7df8s">>}]},{xmlel,<<"thread">>,[],[{xmlcdata,<<"FihhiRmUJYiOdCZDDoFaaRwEZDUbLwuz">>}]}]}
```

- Get tag "to"

```
To_s = fxml:get_tag_attr_s(<<"to">>, El),
To = jid:from_string(To_s),
```

Result:

```
To = {jid,<<"test">>,<<"nhancv.com">>,<<>>,<<"test">>,<<"nhancv.com">>,<<>>}
```

- Get tag body data
```
Body = fxml:get_subtag_cdata(El, <<"body">>),
```
Result:
```
Body = <<"87a8s7df8s7df8s">>
```

Next parsing:
```
_To = {jid,<<"test">>,<<"nhancv.com">>,<<>>,<<"test">>,<<"nhancv.com">>,<<>>}
```

- Parsing "Receiver"
```
Receiver = jid:to_string(jid:tolower(_To)),
```

Result:
```
Receiver = <<"test@nhancv.com/Gajim">>
```

=================COMPLETED==============
```
El = xmpp:encode(Packet),
Sender = jid:to_string(jid:tolower(_From)),
Receiver = jid:to_string(jid:tolower(_To)),
Body = fxml:get_subtag_cdata(El, <<"body">>),
XML = fxml:element_to_binary(El),

?INFO_MSG("create_push_message Sender ~p Receiver ~p XML ~p Body ~p~n", [Sender, Receiver, XML, Body]),    
```

Result:
> Sender <<"test1@nhancv.com/Gajim">> Receiver <<"test@nhancv.com">> XML <<"<message xml:lang='en' to='test@nhancv.com' type='chat' id='481' xmlns='jabber:client'><body>asdfasdfasdfasd</body><thread>ofcoZzGgcoXAGVyaUKLvjoMeHPGxcvDl</thread></message>">> Body <<"asdfasdfasdfasd">>


***

## Parse anything to string:
```
R= io_lib:format("~p",[yourtermhere]),
lists:flatten(R)
```

Example:

Parse binary string to string:
```
Input = <<"test@nhancv.com">>

parsing(Input)
Result: test@nhancv.com
```

Define func:
```
parse_string(Input) ->
    R = lists:flatten(io_lib:format("~p",[Input])),
    string:substr(R,4,string:len(R)-6).
```

