The Dashboard works by processing JMS messages. These messages are sent from the ICAT components as a running log of activities that take place on them. The Dashboard pays attention to the JMS logs of an ICAT and an IDS. The format of these messages can be seen in dashboard.log, located in ```payara41/glassfish/domains/domain1/logs```. The below is a typical example for access to an investigation DOI landing page:

```
Text:   {"userName":"uows/1049734","entityName":"Investigation","entityId":86391511,"query":"SELECT i FROM Investigation i WHERE i.id = 86391511INCLUDE i.investigationUsers AS iu, i.investigationInstruments AS ii, i.type, iu.user, ii.instrument, i.studyInvestigations.study, i.facility"}
Class:                  com.sun.messaging.jmq.jmsclient.TextMessageImpl
getJMSMessageID():      ID:xxxxxxxxxxxxxxxxxxxx
getJMSTimestamp():      1562896024553
getJMSCorrelationID():  null
JMSReplyTo:             null
JMSDestination:         jms_ICAT_log
getJMSDeliveryMode():   PERSISTENT
getJMSRedelivered():    false
getJMSType():           null
getJMSExpiration():     0
getJMSDeliveryTime():   0
getJMSPriority():       4
Properties:             {JMSXDeliveryCount=1, millis=70, operation=search, ip=xxxxxx, start=1562896024483}
```

```uows/1049734``` is the username for the DOI reader, the account that is always used to read information from ICAT for the DOI landing pages. The particular query used by the DOI system to gather information is also shown as a part of the message.
