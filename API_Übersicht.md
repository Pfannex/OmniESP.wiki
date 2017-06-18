API_Übersicht

Some ideas on the API:

We should be able to call the API via posting the arguments to http://thedevice/api.html and get the result back. This is great for testing from the desktop. 

Caller sends JSON

{
  function: "version";
  args: {
          foo: "bar";
        }
}

and gets back JSON

{
  function: "version"; 
  result: "0.507alpha";
}



