When trying to import a plugin if you get an error saying that a type is not found, it might be because there is an active layer of customization above the current plugin assembly in the target environment.

Check the assembly with: Settings -> Customizations -> Customize the system -> Click on plugin assemblies -> click your target assembly -> click solution layers


To fix you can delete the active assembly layer in the web UI.



[[202005261713 Software development related ideas]]