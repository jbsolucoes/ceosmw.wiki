## Tutorial - Creating a Server

Create a form with components:
* TButton Start
* TButton Stop
* TMemo for log
* TCeosServer

![Form with components](http://jbsolucoes.net/ceosmw/howto/server/componentsform.png)

Set CeosServer1 properties:

![CeosServer1 properties](http://jbsolucoes.net/ceosmw/howto/server/ceosproperties.png)

Create a procedure for log:
```pascal
procedure TForm1.Log(AMsg: string);
begin
  Memo1.lines.add(formatdatetime('hh:nn:ss:zzz',now) + #9 + AMsg);
end;
```

Assign event OnRequest in CeosServer1:

![CeosServer1 events](http://jbsolucoes.net/ceosmw/howto/server/ceosevents.png)

Code for OnRequest (add fpjson in uses clause):
```pascal
  AResponse := JSONRPCResult(TJSONString.create('Hello World!'),ARequest.ID);

  Log(format('Response to ID %d',[ARequest.ID]));
```

Assign CeosServer event OnRequestError:
```pascal
  AResponse := JSONRPCError(-32100,'Request error.');

  Log(format('Error: %s',[E.message]));
```

Assign CeosServer1 event OnStart:
```pascal
  Log('Start...');
```

Assign CeosServer1 event OnStop:
```pascal
  Log('Stop...');
```

Button Start OnClick:
```pascal
  CeosServer1.Start;
```

Button Stop OnClick:
```pascal
  CeosServer1.Stop;
```

Build and Run!

![Server running](http://jbsolucoes.net/ceosmw/howto/server/serverrun.png)

**Linux**

In linux project (ubuntu tested) needs use cthreads unit, by default lazarus add UseCThreads directive:
```pascal
uses
  {$IFDEF UNIX}{$IFDEF UseCThreads}
  cthreads,
  {$ENDIF}{$ENDIF}
```
Thanks Osvaldo T Crispim Filho for the test and tip.

**Download**

Source code for this tutorial: [demoserver.zip](http://jbsolucoes.net/ceosmw/howto/server/demoserver.zip)

Best regards

JB