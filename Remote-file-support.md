VMXRay supports exploring virtual disks stored on remote servers. The files need to be served over http. 

This is typically useful when virtual files are not stored on the client/browser machine rather on some file server. Earlier you would have to download the file on the client machine and then specify that local file to browse. 

With new feature, specify URL for the virtual disk file to explore. For example, specify `http://192.168.1.1/virtual_disks/mydisk1.vmdk` in the input text box.

### What is required from the server of specified URL is 

  0. it should be accessible from your browser.
  1. it should support GET request on the URL with 2 parameters 
      - off : for offset of a block to read
      - len : how much data to read
      - For example, the VMXRay would do GET on following URL to read _4096_ bytes at offset _512_ of the file.
   ` http://192.168.1.1/virtual_disks/mydisk1.vmdk?off=512&len=4096`
  2. The server should support CORS. 

### Known Issues
  - ISO/RAW files may not work properly.
  - Bit slower than local file browsing