# How to access B2DROP over WebDav in python


    import easywebdav
    webdav = easywebdav.connect('b2drop.fz-juelich.de', protocol='https', path='/remote.php/webdav/', username='xxx', password='xxx')
    webdav.ls()