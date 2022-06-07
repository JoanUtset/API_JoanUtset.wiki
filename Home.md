# Benvingut a la Wiki de la Api_JoanUtset
## Crides
* api/barris
* api/descarga/{codi_barri}
* api/consulta/{any}/{codi_barri}
## Barris

<table>
  <tr>
    <th>REQUEST</td>
  </tr>
  <tr>
    <td>GET api/barris</td>
  </tr>
</table>

<table>
  <tr>
    <th colspan="3">RESPONSE: JSON</th>
  </tr>
  <tr>
    <th colspan="3">GET api/barris</th>
  </tr>
  <tr>
    <td>Param</td>
    <td>Values</td>
    <td>Description</td>
  </tr>
  <tr>
    <td>barris</td>
    <td>string</td>
    <td>Al escriure barris, mostrarà el nom de tots els barris</td>
  </tr>
</table>

## Descarga

<table>
  <tr>
    <th colspan="3">REQUEST</th>
  </tr>
  <tr>
    <th colspan="3">GET api/descarga/{codi_barri}</th>
  </tr>
  <tr>
    <td>Param</td>
    <td>Values</td>
    <td>Description</td>
  </tr>
  <tr>
    <td>codi_barri</td>
    <td>integer</td>
    <td>Codi barri, que volem descarregar</td>
  </tr>
</table>

<table>
  <tr>
    <th colspan="3">RESPONSE: JSON</th>
  </tr>
  <tr>
    <th colspan="3">GET api/descarga/{codi_barri}</th>
  </tr>
  <tr>
    <td>Param</td>
    <td>Values</td>
    <td>Description</td>
  </tr>
  <tr>
    <td>status</td>
    <td>“OK”/”ERROR”</td>
    <td>Status de la consulta</td>
  </tr>
  <tr>
    <td>id</td>
    <td>integer</td>
    <td>id del registre</td>
  </tr>
  <tr>
    <td>codi_barri</td>
    <td>integer</td>
    <td>id codi barri</td>
  </tr>
  <tr>
    <td>Any</td>
    <td>integer</td>
    <td>Any seleccionat</td>
  </tr>
  <tr>
    <td>Trimestre</td>
    <td>integer</td>
    <td>Num. trimestre</td>
  </tr>
  <tr>
    <td>codi_districte</td>
    <td>integer</td>
    <td>id codi districte seleccionat</td>
  </tr>
  <tr>
    <td>nom_barri</td>
    <td>string</td>
    <td>nom barri seleccionat</td>
  </tr>
  <tr>
    <td>nom_districte</td>
    <td>string</td>
    <td>nom districte seleccionat</td>
  </tr>
  <tr>
    <td>lloguer_mitja</td>
    <td>string</td>
    <td>lloguer mitjà mensual</td>
  </tr>
  <tr>
    <td>preu</td>
    <td>integer</td>
    <td>preu lloguer mitjà barri</td>
  </tr>
  <tr>
    <td>created_at </td>
    <td>date</td>
    <td>data creació registre</td>
  </tr>
  <tr>
    <td>updated_at </td>
    <td>date</td>
    <td>data ultima actualització registre</td>
  </tr>
</table>

## Consulta

<table>
  <tr>
    <th colspan="3">REQUEST</th>
  </tr>
  <tr>
    <th colspan="3">GET api/consulta/{any}/{codi_barri}</th>
  </tr>
  <tr>
    <td>Param</td>
    <td>Values</td>
    <td>Description</td>
  </tr>
  <tr>
    <td>codi_barri</td>
    <td>integer</td>
    <td>Codi barri, que volem consultar</td>
  </tr>
  <tr>
    <td>any</td>
    <td>integer</td>
    <td>any consultar preu</td>
  </tr>
</table>

<table>
  <tr>
    <th colspan="3">RESPONSE: JSON</th>
  </tr>
  <tr>
    <th colspan="3">GET api/consulta/{any}/{codi_barri}</th>
  </tr>
  <tr>
    <td>Param</td>
    <td>Values</td>
    <td>Description</td>
  </tr>
  <tr>
    <td>status</td>
    <td>“OK”/”ERROR”</td>
    <td>Status de la consulta</td>
  </tr>
  <tr>
    <td>id</td>
    <td>integer</td>
    <td>id del registre</td>
  </tr>
  <tr>
    <td>codi_barri</td>
    <td>integer</td>
    <td>id codi barri</td>
  </tr>
  <tr>
    <td>Any</td>
    <td>integer</td>
    <td>Any seleccionat</td>
  </tr>
  <tr>
    <td>Trimestre</td>
    <td>integer</td>
    <td>Num. trimestre</td>
  </tr>
  <tr>
    <td>codi_districte</td>
    <td>integer</td>
    <td>id codi districte seleccionat</td>
  </tr>
  <tr>
    <td>nom_barri</td>
    <td>string</td>
    <td>nom barri seleccionat</td>
  </tr>
  <tr>
    <td>nom_districte</td>
    <td>string</td>
    <td>nom districte seleccionat</td>
  </tr>
  <tr>
    <td>lloguer_mitja</td>
    <td>string</td>
    <td>lloguer mitjà mensual</td>
  </tr>
  <tr>
    <td>preu</td>
    <td>integer</td>
    <td>preu lloguer mitjà barri</td>
  </tr>
  <tr>
    <td>created_at </td>
    <td>date</td>
    <td>data creació registre</td>
  </tr>
  <tr>
    <td>updated_at </td>
    <td>date</td>
    <td>data ultima actualització registre</td>
  </tr>
</table>
