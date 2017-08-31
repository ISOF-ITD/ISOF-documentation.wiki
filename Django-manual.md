## Django admin
### Admin datetime error
För att undvika kortsiktigt, sätt:
```
settings.py
USE_TZ = False
```
DatabaseError: (1292, "1292: Incorrect datetime value: '2017-03-31 15:01:36.616000+00:00' for column 'expire_date' at row 1", None)
## Skapa nytt django-projekt
pyCharm
File-New project-Django APPSNAME, så namn blir rätt pyCharm-inställningar kring namnet

```
pyCharm django-project Struktur:
projectContainerAnyName
├───.idea
│   └───inspectionProfiles
├───projectname
       settings.py
       urls.py
       wsgi.py
       __init__.py
└───templates
    manage.py
    radgivning
    templates
```
## Test av PyCharm-inställningar versionshanterade i git
pyCharm
Create project django djangoapps, så namn blir rätt pyCharm-inställningar

Rename djangoapps till djangoapps_pc. Måste klona till tom mapp från github.

SourceTree clone:
https://github.com/ISOF-ITD/djangoapps
C:\Users\localperla331\PycharmProjects\djangoapps

kopiera allt från djangoapps_pc till djangoapps

Source tree commit: 
Första version. Inklusive pyCharm projektinställningar.

Test
```runserver 0.0.0.0:8000```

push till master om inte ägare github-projekt och inte rättigheter.
git -c diff.mnemonicprefix=false -c core.quotepath=false -c credential.helper=manager-st push -v --tags origin master:master
remote: Permission to ISOF-ITD/djangoapps.git denied to perlaaso.
fatal: unable to access 'https://github.com/ISOF-ITD/djangoapps/': The requested URL returned error: 403
Pushing to https://github.com/ISOF-ITD/djangoapps

Completed with errors, see above.

## models.ImageField

Krävs att Pillow blir installerad.
```pip install Pillow```