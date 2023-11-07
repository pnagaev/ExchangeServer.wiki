# Exchange Server не работает, если менее 50% DC недоступны.

Необходимо отредактировать параметры в файле

Microsoft.Exchange.Directory.TopologyService.exe.config (Bin folder):<br>
MinSuitableServer = “1” (by default value is missing on CU11/12)<br>
MinPercentageOfHealthyDC = “10” (by default value is 50)




