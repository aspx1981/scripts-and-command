# Search inside Text field containing Binary Data:
select * from _table_ where instr(_field_, CAST('_text_' AS BLOB)) > 0;
# Search inside NOT Text field containing Binary Data:
select * from _table_ where instr(_field_, CAST('_text_' AS BLOB)) = 0;
