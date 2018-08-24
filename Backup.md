# Backup

Commands to copy the home directory of the nbgrader admin and the nbgrader database.

## SSH configuration

**Generate a SSH key**  
(`-N ''` sets empty password)  
```
ssh-keygen -t rsa -b 4096 -N '' -f ~/.ssh/id_EXAMPLE_CS_UPB_DE
```

**Copy public key to server**  
```
ssh-copy-id -i ~/.ssh/id_EXAMPLE_CS_UPB_DE ADMIN@EXAMPLE.CS.UPB.DE
```

**Add identity to client/agent**  
```
ssh-add -l                           # List identities
ssh-add ~/.ssh/id_EXAMPLE_CS_UPB_DE  # Add identity
ssh-add -l                           # Check if identity was added
ssh ADMIN@EXAMPLE.CS.UPB.DE          # Test
```

**Troubleshooting: Fix permissions warning** 
```
chmod go-rwx ~/.ssh/id_EXAMPLE_CS_UPB_DE
```

## Backup command
(`-r` recursively copies directories)  
```
rsync -r -e ssh ADMIN@EXAMPLE.CS.UPB.DE:FILEORDIR LOCALDIR
```