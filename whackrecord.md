In order to generate whack messages for unit test cases (this also can be important for bug reports), do the following:
`ipsec whack --whackrecord sun-netnet.record
`ipsec auto --add net-net`
`ipsec whack --whackstoprecord sun-netnet.record`

(note whackstoprecord neeting an argument is a bug present in version <2.6.43)
