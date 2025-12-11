Unfortunately, when opening a Code Review (CR) in **Visual Studio (VS)**, it is not possible to:
- open the CR directly, nor
- specify which **TFS Project** VS should connect to.

Because of this limitation, a practical workaround is to create a folder that contains a subfolder for each TFS project, and inside each subfolder place a simple **solution (SLN)**.  
When you need to open a specific CR, you simply open the corresponding SLN for that project in VS.  
Once Visual Studio is open, navigate to **Team Explorer → My Work**, where the relevant CRs will appear automatically.

---

## Steps

### 1. Create a new workspace

```cmd
tf workspace /new /comment:"map all root folders" tfs_magic /collection:"https://XXX/tfs/defaultcollection"
```

### 2. Generate the directory structure

Use the script that creates subfolders for all TFS projects:
[scripts/tfs_magic.ps1](https://github.com/sharapanoff/plam_tfs_wi/blob/master/scripts/tfs_magic.ps1)

This script generates a local folder structure mirroring the TFS root and places a template solution inside each folder.

### Notes

- The SLN files themselves are not checked in.

- The content of the template simple.slnx file is:
```xml
<Solution>
  <Properties Name="TeamFoundationVersionControl">
    <Property Name="SccEnterpriseProvider" Value="{4CA58AB2-18FA-4F8D-95D4-32DDF27D184C}" />
    <Property Name="SccLocalPath0" Value="." />
    <Property Name="SccNumberOfProjects" Value="1" />
    <Property Name="SccTeamFoundationServer" Value="https://XXX/tfs/defaultcollection" />
  </Properties>
</Solution>
```
