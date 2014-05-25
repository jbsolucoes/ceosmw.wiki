## Tutorial - Creating a Client

Create a form with components:

* TButton Call
* TMemo
* TCeosClient

![Components form](http://jbsolucoes.net/ceosmw/howto/client/componentsform.png)

Set CeosClient1 properties:

![CeosClient1 properties](http://jbsolucoes.net/ceosmw/howto/client/ceosclientproperties.png)

Button Call OnClick:
```pascal
  memo1.text := CeosClient1.Call('Hi',[],123);
```

With server application running, build and run!

![Client running](http://jbsolucoes.net/ceosmw/howto/client/clientrunning.png)

**Download**

Source code for this tutorial: [democlient.zip](http://jbsolucoes.net/ceosmw/howto/client/democlient.zip)

Best regards

JB