


8.2 Software Based Art: system information, dependencies
This experiment is about collecting dependencies from a SBA, as described in paragraph 4.1. The PET tool is executed on the SBA and will extract a series of information useful for the understanding and future use of the SBA. For the SBA scenario, PET is especially useful in capturing a snapshot of the system specification and graphical configurations. Furthermore, the system resource usage can be monitored and extracted in the sheer curation mode to be used for a comparison of behavior patterns between different SBA installations. However, PET has its limits for this scenario, as it won't provide analyzing mechanisms for such patterns. Also, information that lies outside of the computer system environment of the SBA is not reachable for the PET, such as the actual SBA installation details that are manually captured (for example model of display, how it is installed, ...).
8.2.1 System information snapshot
Various information pertinent to the scenario of emulating an environment of an SBA, as described in section 4.5.1 can be extracted by the PET with a snapshot extraction. This mainly includes information that doesn't change continuously, such as the system’s hardware specification or installed graphic drivers.
Table 3 shows an extract of the result of a snapshot extraction executed by the PET. The significant information includes system hardware specifications, CPU, system graphic settings (e.g. installed fonts and display information), and information about the operating system and the development toolkit used to program the SBA's software.

Extraction Module: CPU specification snapshot


model
Intel Core(TM)i5-3470CPU@ 3.20GHz    
totalCores
4
Extraction Module: Graphic System properties snapshot


font_family_names
“Bitstream”, “Charter", "Cantarell", ...
displayInformation
isDefaultDisplay=true, refreshRate=60 ..
Extraction Module: Operating System properties


user_language
En
os_name
Linux
Extraction Module: Java installation information


java_home
/opt/java/jre
java_vendor
Oracle Corporation
java_version
1.7.0_15

Table 3: Extract of results for the SBA example showing SEI captured in a snapshot extraction

In addition to this, information that changes constantly has to be captured continuously in PET’s sheer curation mode. For the SBA scenario this is mainly the use of system resources. A measurement of resource usage values over a long period of time can be analysed to identify behaviour patterns, which can be used to validate the correct behaviour of a new software installation. Other examples of measurements are those of CPU usages, executed by PET's “CPU usage monitoring”-module, whereby the changes over time can be traced.
Another example of such runtime information that can be collected and be useful for assessing the dependencies of a SBA is the file-system and network usage information (all the files and network connections used during the execution of the SBA) that can be collected by the PET tool with a specific extraction profile.
The extraction results enable the configuration and emulation of a new environment for a SBA, as described in the example in section 4.6.1.
8.2.2 Extracting font dependencies     
The PDF format gives the ability to embed the font types used in a document, to guarantee faithful reproduction of the document even when the DO is moved to an environment that does not include them. However, it is still possible to create PDF documents without including the necessary fonts (for example, it can be a user choice or a the font can be blacklisted in the PDF creating application). To recognize such external font dependencies, that are particularly relevant in the case of a PDF file used in a SBA, the module will analyse PDF files and extract a list of used but not embedded fonts. This list determines dependencies between the DO and the listed fonts, relevant for accurate rendering
8.2.3 Experiments on SBA: Brutalism
The following experiment was run on a real software based artwork, Jose Carlos Martinat’s  “Brutalismo, Ambiente de Stereo Realidad,” from 2007. 
In [18] the artwork is described as “a sculpture with a software element which searches the internet for phrases incorporating the word “Brutalismo”. The sentences found are then printed out by industrial printers similar to cash machine printers. The printers then cut the till roll so that scraps of paper gather on the floor around the sculpture. “
We executed PET on a virtual machine running an image of the artwork with the intention of a deeper understanding of the artwork. The experiment was done in two separate sessions, by using remote desktop technology installed on the SBA virtual machine image. 
First the PET is downloaded and extracted in the Download folder; all the data it will create and modify is contained within the extracted folder. Since there was not an appropriate version of the Java VM installed on the system, a local version of Java was extracted in the download folder. This will have only a local, reversible effect, while keeping the original system installation of Java untouched. The situation brought up the consideration that it should be made clear to the users that the local installation of PET and Java would not interfere with the existing Java installed on the system and would be reversible by simply removing the respective folders.
We have run a simple extraction of the environment information with the PET, by executing a “snapshot” similar to the experiment executed in 8.2.1. The extracted information includes a list of running processes with details of each, and other important environment information. 
The running process list includes:
the mysql daemon process  
the inicio process: "/bin/bash", "/home/arturo/inicio.sh" run as root user
We have also looked for the existence of software written in Java in the system (.class, .jar, .java files), as we understand that the original SBA was using that language, but were not able to find any. We also looked for running processes that could be implementing the SBA, and we think the only process important for this SBA is the MYSQL process.
The “Brutalism” artwork contains printers. A couple of short scripts in the user folder seem to be implementing the actual printing (there are at least 2 versions of them); the running process is “inicio.sh” as in the process list. The script is simple:
Select a random row from a table of lines to print, that are stored in a running MySQL table. The lines are not removed from the table, so there is possibility for repetition, but that also means there will always be new lines to extract;
The line is sent to the printer; there seems to be a version of the script using line printers, and another using USB printers. 
It would be relatively simple and probably sensible to extract the contents of the MySQL DB to a plain text file, to make it simpler to update the system in the future. The software logic, as far as we could see in the VM, seems really quite simple and so not problematic to reproduce with a future technology, should the need arise. The data accessed for the printing seems to be all local, and no actual connection to external server seems to be made as this would be performed by the script. Of course, it would be important to validate this with the creators to make sure all details are covered. Initial discussions with the artist established that it is important to display current data from live searches. Currently the database acts as a valuable record of the search results and should be exported after each display. The JAVA software will have to be updated periodically to cope with  any external service changes. 
We conclude that PET was helpful to investigate the artwork for a deeper understanding. Still, as SBA has a very customized nature, our experiment confirmed our suspicion that these type of use cases is likely to require more manual intervention compared to other more standardised cases such as the one we examined in section 8.1. The execution of monitoring daemons over a longer period of time would be an interesting follow on experiment offering the potential for  a deeper investigation of the artworks behaviour. 