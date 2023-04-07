Minimeg is a small subset of Nutmeg that is suitable for writing configuration files. 

Nutmeg regards configuration files as nothing more than source-code that are loaded at start-up time. But simply loading arbitrary source code into a compiled program would be very unsafe as it could add arbitrary behaviour. So configuration files are limited to the Minimeg subset, which is safe to load.

To use a configuration file, the Nutmeg compiler must be given a configuration file template that defines the variables that the configuration file will supply at run-time. These should have the file extension '.minimeg', which the compiler recognises specially.

 

By default, the Nutmeg runtime looks for configuration files in the same folder as the compiled bundle. 