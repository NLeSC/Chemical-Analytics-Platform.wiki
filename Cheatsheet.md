Cheatsheet

<!-- TOC depth:6 withLinks:1 updateOnSave:1 orderedList:0 -->

- [Accounts](#accounts)
	- [Login account](#login-account)
	- [Database account](#database-account)
- [Locations & Links](#locations-links)
- [Applications](#applications)
    - [RDkit](#RDkit)
    - [Camb](#Camb)
- [Chembl database tables](#chembl-database-tables)
- [Upgrading](#upgrading)
	- [Performing a self upgrade](#performing-a-self-upgrade)
	- [Replacing VM](#replacing-vm)

<!-- /TOC -->

# Accounts

## Login account

* **Username** - vagrant
* **Password** - vagrant

User has sudo rights.

## Database account

* **Username** - vagrant
* **Password** - no password set
* **Database** - vagrant
* **Hostname** - localhost
* **Port** - 5432
* **Schema** - public

# Locations & Links

* **Shared folder**
    * **Inside virtual machine** - /vagrant
    * **Outside virtual machine** - folder with Vagrantfile
* **Wiki** - [http://localhost:4567/Welcome](http://localhost:4567/Welcome)

# Applications

Commands on terminal command line to launch application.
Most of the applications can also be found in the start menu under Education folder.

* **Fpocket** - fpocket, protein cavity detection, http://fpocket.sourceforge.net/
* **Openbabel** - babel, converting chemical file formats, http://openbabel.org/
* **PyMOL** - pymol, molecular visualization system, http://pymol.org/

## RDkit

RDkit (http://rdkit.org) has been installed with Python bindings and PostgreSQL cartridge. It can be used in Python scripts, Knime workflows or Postgresql tables.

## Camb

Camb (https://github.com/cambDI/camb) a chemistry aware model builder. Available as an R package.

# Chembl database tables

The [Chembl](https://www.ebi.ac.uk/chembldb/) Postgresql database can be created in the virtual machine by running the following script:
```
chembldb_create <chembl_version>
```

When the script is run:

1. Downloads Chembl dump from EBI.
2. Imports dump into Postgresql.
3. Creates rdkit tables with molecules (mols_rdkit) and fingerprints (fps_rdkit).
3. Create db account `chembl` with password `chembl`.

It takes several hours for the script to finish.
Connect to database on the command line using (replace &lt;chembl version&gt; with version printed by script):
```
PGPASSWORD=chembl psql -h localhost -U chembl chembl_<chembl version>
```

# Upgrading

The VM can be upgraded in 2 ways.

## Performing a self upgrade

By running following command in a terminal inside the VM:

```
sudo vagrant_upgrade
```

This will run the latest provisioning scripts.

Make sure there are no applications open, as the application or machine might need to be restarted.

## Replacing VM

Destroying the current one and downloading a new one. 
The VM can be replaced by running the following commands in a vagrant prompt:

```
# In a terminal go to the directory in which you ran `vagrant up` previously, the directory should contain a file called `Vagrantfile`.
vagrant destroy
vagrant box update --box nlesc/chemical-analytics-platform
vagrant up
```

Note! The `vagrant destroy` command will remove the Virtual Machine, including any changes that where made inside of it, but will keep the contents of the directory with the file called `Vagrantfile`.
