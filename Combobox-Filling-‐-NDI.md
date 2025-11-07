set query1 = netsiscore.NetLibDB.GetNewQuery
<br>
query1.RECSQL("SELECT SIRKET FROM NETSIS..SIRKETLER30 ORDER BY SIRKETYILI DESC")
<br>
<br>
Do While Not query1.EOF
<br>
&nbsp;&nbsp;  SIRKET_C.Items.Add(query1.FIELDBYNAME("SIRKET").AsString)
<br>
&nbsp;&nbsp;  query1.Next '
<br>
Loop