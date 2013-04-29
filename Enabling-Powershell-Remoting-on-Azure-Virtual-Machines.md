With the Azure release of the April 26 2013 it go a whole lot simpler to enable Powershell Remoting on Azure Virtual Machines. As a result, deploying to your Azure Machines using Unfold becomes super easy.

When you create a Virtual Machine _From Gallery_ there is a checkbox that configures Powershell Remoting on the machine you're going to create. The process is described in these two blog posts.

* http://weblogs.asp.net/scottgu/archive/2013/04/26/windows-azure-improvements-to-virtual-networks-virtual-machines-cloud-services-and-a-new-ruby-sdk.aspx
* http://fabriccontroller.net/blog/posts/using-remote-powershell-with-windows-azure-virtual-machines/

Before you can deploy your app to the virtual machine using Unfold, there are two more steps you need to complete

1. Once you've created the virtual machine, add the certificate to your *Trusted Root Certification Authorities* (as described in the second blog post)
2. Add your user account as a _Generic Credential_ to the Windows _Credential Manager_. You can easily access this application through the start menu and typing "Credential Manager". As name or internet address fill in *yourapp.cloudapp.net*

Now, all that's left to do is adding the machine to your deployment configuration:

    Set-Environment azure {
        Set-Config machine "yourapp.cloudapp.net"
        Set-Config port     54355 
        Set-Config basePath "c:\deployments\yourapp"
    }

Once that's done you can now deploy to Azure using the following Powershell command

    .\unfold.ps1 deploy -to azure
