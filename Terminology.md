<table class="wrapped relative-table" style="width: 48.7607%;">
  <colgroup>
    <col style="width: 3.71403%;"/>
    <col style="width: 15.2558%;"/>
    <col style="width: 81.0253%;"/>
  </colgroup>
  <tbody>
    <tr>
      <th>No.</th>
      <th>Name</th>
      <th colspan="1">Description</th>
    </tr>
    <tr>
      <td>1</td>
      <td>Projects</td>
      <td colspan="1">Project is a collection of folders and API endpoints. When generating the code and docker image, all folders and API endpoints will be generated into one.</td>
    </tr>
    <tr>
      <td>2</td>
      <td>Folder</td>
      <td colspan="1">Folder is a collection of API endpoints for a specific subject, like User, Product, Customer, etc.</td>
    </tr>
    <tr>
      <td>3</td>
      <td>API endpoint</td>
      <td colspan="1">API endpoint is a basically URL which contains the resources on the server side, it will be used by API user.</td>
    </tr>
    <tr>
      <td colspan="1">4</td>
      <td colspan="1">API Set</td>
      <td colspan="1">API Set is the instance of the API code generated from the project, it is deployed to hosting platform.  One project can generate multiple versions of code, and each version code can generate a corresponding docker image, the docker image could be published to hosting platform multiple time, using different API set name. </td>
    </tr>
    <tr>
      <td colspan="1">5</td>
      <td colspan="1">User (Project)</td>
      <td colspan="1">The user who can access the project</td>
    </tr>
    <tr>
      <td colspan="1">6</td>
      <td colspan="1">Role (Project)</td>
      <td colspan="1">There're 3 types of role, <em>Owner</em>, <em>Contributor </em>and <em>Reader</em>. Reader can only view the content of project; Contributor has all permissions of Reader, in addition, it can modify the contents of project; Owner has all permissions of Reader, in addition, it can manage the users of the project.</td>
    </tr>
    <tr>
      <td colspan="1">7</td>
      <td colspan="1">Variable Group (Project)</td>
      <td colspan="1">Variables are mainly used when publishing to hosting platform, those variables are mainly fetched from Veracity Identity, will be pushed to hosting platform as environment variables for the image published. The variables group contains multiple groups. Some variables are not allowed to modify.</td>
    </tr>
    <tr>
      <td colspan="1">8</td>
      <td colspan="1">RLS Group</td>
      <td colspan="1">RLS stands for Row Level Security. The RLS group is a logic group used to implement RLS feature.</td>
    </tr>
   
  </tbody>
</table>
