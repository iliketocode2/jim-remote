# Jim Remote

A phone page for talking to **jim**, an Arduino UNO Q running a small language model
(ME193 final project, Tufts). Hold to talk: Safari turns your speech into text, the page
sends it to jim over MQTT (`wss://test.mosquitto.org:8081`, topic `ME193/q/will/cmd`), and
speaks jim's replies, using recorded clips for jim's common phrases and the phone's voice
for the rest.

Open it at **https://iliketocode2.github.io/jim-remote/** and tap Start.

The page holds no secrets: everything goes through the public test broker, so anyone
listening on those topics can read the conversation.
