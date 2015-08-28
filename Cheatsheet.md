Cheatsheet

<!-- TOC depth:6 withLinks:1 updateOnSave:1 orderedList:0 -->

- [Accounts](#accounts)
	- [Login account](#login-account)
	- [Database account](#database-account)
- [Locations & Links](#locations-links)
- [Applications](#applications)
- [Chembl database tables](#chembl-database-tables)
<!-- /TOC -->

# Accounts

## Login account

* **Username** - vagrant
* **Password** - vagrant

User has sudo rights.

## Database account

* **Username** - mychembl
* **Password** - read
* **Database** - chembl_20
* **Hostname** - localhost
* **Port** - 5432
* **Schema** - public

# Locations & Links

* **Shared folder**
    * **Inside virtual machine** - /vagrant
    * **Outside virtual machine** - folder with Vagrantfile
* **Wiki** - [http://localhost:4567/Welcome](http://localhost:4567/Welcome)
* **myChembl launchpad** - [http://localhost](http://localhost)
* **phpPgAdmin** - [http://localhost/phppgadmin](http://localhost/phppgadmin)
    * **Username** - mychembl
    * **Password** - read
* **iPython Notebooks** - [http://localhost:9612](http://localhost:9612)

# Applications

Commands on terminal command line to launch application.
Most of the applications can also be found in the start menu under Education folder.

* **Knime** - knime
* **Fpocket** - fpocket
* **Openbabel** - babel
* **PyMOL** - pymol

# Chembl database tables

The virtual machine contains a copy of the Chembl database.
Additional tables:

* **mols_rdkit** - contains the ChEMBL molecules RDKit representation in the column named 'm'.
* **fps_rdkit** - contains six fingerprint representations of the ChEMBL molecules created using RDKit.
