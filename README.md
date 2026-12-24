# Overview

The Hydro Lodge WordPress Database repository contains MySQL/MariaDB database-storage files associated with the Hydro Lodge WordPress content-management system. It supports the management of content intended for use within the Hydro Lodge App.

## Purpose

This repository maintains database materials representing the information managed through WordPress, including:

- Articles and posts.
- Categories and content organization.
- Comments and user information.
- Site configuration and related metadata.

These materials support the development and examination of the Hydro Lodge content-management component.

## Relationship to Other Projects

This repository supports [Hydro Lodge WordPress](https://github.com/ysslincofficial/HydroLodge-WordPress), which manages and publishes content. The [Hydro Lodge Server](https://github.com/ysslincofficial/Hydrolodge-Server) provides backend endpoints for retrieving WordPress posts and categories, while the [Hydro Lodge App](https://github.com/ysslincofficial/Hydro-Lodge-App) is intended to present that content to users. The Server maintains its own separate application database.

## Repository Contents

The Hydro Lodge project is organized across several connected repositories:

- [Hydro Lodge](https://github.com/ysslincofficial/Hydro-Lodge): Central project overview.
- [Hydro Lodge App](https://github.com/ysslincofficial/Hydro-Lodge-App): User-facing companion application.
- [Hydro Lodge Server](https://github.com/ysslincofficial/Hydrolodge-Server): Backend services and application data management.
- [Hydro Lodge General](https://github.com/ysslincofficial/Hydrolodge-General-Repo): Technical references and draft API schema.
- [Hydro Lodge WordPress](https://github.com/ysslincofficial/HydroLodge-WordPress): WordPress installation and content-management platform.
- [Hydro Lodge Sensor](https://github.com/ysslincofficial/Hydro-Lodge-Sensor): Experimental EIT measurement and reconstruction.

## Setup and Running

- This repository contains raw MySQL/MariaDB table-storage files, not a portable SQL database export or a standalone application.
- The `wordpress/` directory contains twelve WordPress tables, represented by `.frm` and `.ibd` file pairs.
- The directory also includes a `db.opt` file.
- No verified database restoration procedure is currently documented.
- These files should not be treated as a ready-to-import database or a complete, independently runnable WordPress installation.

## Development Status

The repository contains demonstration database-storage materials for twelve WordPress tables. The table files are accompanied by database configuration information, but the repository does not include a portable SQL export or a verified procedure for restoring the materials into a working WordPress installation. Operational integration with the other Hydro Lodge components has not been established.

## Development Direction

The intended direction is to provide a dependable database foundation for Hydro Lodge WordPress and its content-management role within the App. Further development can establish documented database structures, reproducible development data and reliable connections between WordPress, the Server and the App.

## Licensing

Original Hydro Lodge materials owned by or authorized for licensing by YSSL Inc. are governed by the [Hydro Lodge MIT License](https://github.com/ysslincofficial/Hydro-Lodge-App/blob/main/LICENSE). WordPress, database software and third-party materials remain subject to their respective licensing terms.

## Support

Support helps advance the development and integration of the Hydro Lodge database and its connected application components.
[Support YSSL Inc. on GitHub Sponsors](https://github.com/sponsors/ysslincofficial) or contact [hi@yoursweetspot.life](mailto:hi@yoursweetspot.life).
