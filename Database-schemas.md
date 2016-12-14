**users table**
<style type="text/css">
.tg  {border-collapse:collapse;border-spacing:0;margin:0px auto;}
.tg td{font-family:Arial, sans-serif;font-size:14px;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
.tg th{font-family:Arial, sans-serif;font-size:14px;font-weight:normal;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
</style>
<table class="tg">
  <tr>
    <th class="tg-031e">id</th>
    <th class="tg-031e">name</th>
    <th class="tg-031e">password</th>
    <th class="tg-031e">avatar</th>
  </tr>
  <tr>
    <td class="tg-031e">INTEGER</td>
    <td class="tg-031e">STRING</td>
    <td class="tg-031e">STRING</td>
    <td class="tg-031e">STRING</td>
  </tr>
</table>

The avatar property is meant to be the url to an image.

**routines table**

<style type="text/css">
.tg  {border-collapse:collapse;border-spacing:0;margin:0px auto;}
.tg td{font-family:Arial, sans-serif;font-size:14px;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
.tg th{font-family:Arial, sans-serif;font-size:14px;font-weight:normal;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
.tg .tg-2cdi{font-weight:bold;font-style:italic;background-color:#ffce93;color:#000000;vertical-align:top}
.tg .tg-yw4l{vertical-align:top}
</style>
<table class="tg">
  <tr>
    <th class="tg-031e">id</th>
    <th class="tg-031e">name</th>
    <th class="tg-031e">description</th>
    <th class="tg-031e">start_time</th>
    <th class="tg-yw4l">end_time</th>
    <th class="tg-yw4l">repeat</th>
    <th class="tg-yw4l">completed</th>
    <th class="tg-2cdi">userId (foreign key)</th>
  </tr>
  <tr>
    <td class="tg-031e">INTEGER</td>
    <td class="tg-031e">STRING</td>
    <td class="tg-031e">TEXT</td>
    <td class="tg-031e">TIME</td>
    <td class="tg-yw4l">TIME</td>
    <td class="tg-yw4l">JSON</td>
    <td class="tg-yw4l">BOOLEAN</td>
    <td class="tg-2cdi">INTEGER</td>
  </tr>
</table>

 The repeat property has a type of JSON and takes the form
`{`
    `Monday: BOOLEAN, `
    `Tuesday: BOOLEAN, `
    `Wednesday: BOOLEAN, `
    `Thursday: BOOLEAN, `
    `Friday: BOOLEAN, `
    `Saturday: BOOLEAN, `
    `Sunday: BOOLEAN`
`}`



**tasks table**

<style type="text/css">
.tg  {border-collapse:collapse;border-spacing:0;margin:0px auto;}
.tg td{font-family:Arial, sans-serif;font-size:14px;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
.tg th{font-family:Arial, sans-serif;font-size:14px;font-weight:normal;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
.tg .tg-2cdi{font-weight:bold;font-style:italic;background-color:#ffce93;color:#000000;vertical-align:top}
.tg .tg-yw4l{vertical-align:top}
</style>
<table class="tg">
  <tr>
    <th class="tg-031e">id</th>
    <th class="tg-031e">name</th>
    <th class="tg-031e">description</th>
    <th class="tg-yw4l">completed</th>
    <th class="tg-2cdi">routineId (foreign key)</th>
  </tr>
  <tr>
    <td class="tg-031e">INTEGER</td>
    <td class="tg-031e">STRING</td>
    <td class="tg-031e">TEXT</td>
    <td class="tg-yw4l">BOOLEAN</td>
    <td class="tg-2cdi">INTEGER</td>
  </tr>
</table>

**histories table**

<style type="text/css">
.tg  {border-collapse:collapse;border-spacing:0;margin:0px auto;}
.tg td{font-family:Arial, sans-serif;font-size:14px;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
.tg th{font-family:Arial, sans-serif;font-size:14px;font-weight:normal;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
.tg .tg-2cdi{font-weight:bold;font-style:italic;background-color:#ffce93;color:#000000;vertical-align:top}
.tg .tg-yw4l{vertical-align:top}
</style>
<table class="tg">
  <tr>
    <th class="tg-031e">id</th>
    <th class="tg-yw4l">date</th>
    <th class="tg-yw4l">completed</th>
    <th class="tg-yw4l">userId (foreign key)</th>
    <th class="tg-2cdi">routineId (foreign key)</th>
  </tr>
  <tr>
    <td class="tg-031e">INTEGER</td>
    <td class="tg-yw4l">DATE</td>
    <td class="tg-yw4l">BOOLEAN</td>
    <td class="tg-yw4l">INTEGER</td>
    <td class="tg-2cdi">INTEGER</td>
  </tr>
</table>