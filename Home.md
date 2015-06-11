set serveroutput on; --Es para ponerlo enb modo de depuracion y para ver las salidas de output

DECLARE
algo VARCHAR2(120);
BEGIN
DBMS_OUTPUT.PUT_LINE('Probaremos un cursor implicito');

--cursor implicito
SELECT nombre INTO algo FROM USUARIO1 WHERE ID_USUARIO1=1;
DBMS_OUTPUT.PUT_LINE('En la memoria global esta'||algo);  ------  ||los paint son para concatenar
END;
/

--el mismo ejercicio con un cursor explicito para obtener muchas filas de memoria
declare
  cursor CUR_USUARIO1 is select * from USUARIO1;
begin
  for REC_USUARIO IN CUR_USUARIO1 loop
  DBMS_OUTPUT.PUT_LINE('En este momento esta en memoria:'||REC_USUARIO.nombre);
  end loop;
  end;
  /
