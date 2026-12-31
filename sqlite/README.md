select * from calendarobjects where calendarid=28 and instr(calendardata, CAST('APPLE' AS BLOB)) = 0;
