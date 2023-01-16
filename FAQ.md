## I'm getting RTM token error, what can I do?
You can do one of these three things:
1. Disable RTM
```jsx
         <AgoraUIKit
            rtcProps={{
              appId: '<Your Agora App ID>',
              channel: 'test',
              disableRtm: true,
            }}
...
```
This will disable features like remote mute and usernames.

2. Use RTC & RTM tokens:
```jsx
         <AgoraUIKit
            rtcProps={{
              appId: '<Your Agora App ID>',
              channel: 'test',
              token: '<RTCTOKEN>',
            }}
            rtmProps={{
              username: String(new Date().getTime()).slice(-6),
              displayUsername: true,
              token: '<RTMTOKEN>',
            }}
...
```
3.  Use [agora-token-service](https://github.com/AgoraIO-Community/agora-token-service/) and just pass the depoloyed URL:
```jsx
         <AgoraUIKit
            rtcProps={{
              appId: '<Your Agora App ID>',
              channel: 'test',
              tokenUrl: 'https://example.com/'
            }}
...
```