<html lang="en-US">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <img src = "DTE_Bank_wxO.png"
    	width="auto" height="1200"
         alt = "New Watson Assistant Bank" />

</head>

<script>
  window.wxOConfiguration = {
    orchestrationID: "20261023-1336-0459-7078-f639d4c0e685_20261026-1034-0208-4082-17eddea516c7",
    hostURL: "https://eu-central-1.dl.watson-orchestrate.ibm.com",
    rootElementID: "root",
    chatOptions: {
        agentId: "fc4b0699-e807-4efa-94be-22fcfa6c1e92", 
        agentEnvironmentId: "2b02525d-b661-4ebf-b7de-a3e515acb396",
    }
  };
  setTimeout(function () {
    const script = document.createElement('script');
    script.src = `${window.wxOConfiguration.hostURL}/wxochat/wxoLoader.js?embed=true`;
    script.addEventListener('load', function () {
        wxoLoader.init();
    });
    document.head.appendChild(script);
  }, 0);                     
</script>


<body></body>

</html>
