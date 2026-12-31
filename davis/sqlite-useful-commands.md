# Search inside calendar VEVENT items containing text as Binary Data:
select * from calendarobjects where calendarid= XX and instr(calendardata, CAST('XXXX' AS BLOB)) > 0;
