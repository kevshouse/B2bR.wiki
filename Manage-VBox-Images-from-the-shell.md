### To see installed vms:
`VBoxManage list vms`
```bash
 % VBoxManage list vms                                              
"<inaccessible>" {431ee6a3-5582-4290-9f4e-39509bbf09e2}
"Born2beroot_clone2" {182f5d4d-8d2b-4447-8bfb-6b3392520afc}
"Born2beroot" {f77221d9-972e-4e7a-a101-7b6e4c165f4a}
"Born2berootKA" {50033de5-1d38-4741-97bf-d9ca88dce34d}
"Born2berootKA Clone1" {1c42cd7c-4109-48d7-bbc5-9dca73cb5674}
"Born2berootKA Clone2" {cf2bc639-7e00-4f75-9f21-68378489be36}
"Born2berootKA Clone3" {e39274c6-cbea-49e5-81f5-673d5dd59aad}

```
### Full Clone:
`VBoxManage clonevm <vmname>|<uuid> --name <newname> --register`
```bash
 % VBoxManage clonevm 182f5d4d-8d2b-4447-8bfb-6b3392520afc --name testclone --register
0%...10%...20%...30%...40%...50%...60%...70%...80%...90%...100%
Machine has been successfully cloned as "testclone"


```
### Linked Clone:
`VBoxManage clonevm <vmname>|<uuid> --name <newname> --linked --register`

### Varify:
`VBoxManage list vms`
____________________________________________________________________________________