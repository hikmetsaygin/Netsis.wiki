set query1 = netsiscore.NetLibDB.GetNewQuery
query1.RECSQL("SELECT SIRKET FROM NETSIS..SIRKETLER30 ORDER BY SIRKETYILI DESC")

Do While Not query1.EOF
SIRKET_C.Items.Add(query1.FIELDBYNAME("SIRKET").AsString)
query1.Next '
Loop