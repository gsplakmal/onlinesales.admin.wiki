# Introduction
This wiki page serves as a guide for establishing consistent folder and file naming conventions within projects that utilize React and TypeScript.
# Folder structure
The project files are grouped into folders to ensure proper structuring and organization.
```
src
├─ components
├─ features
├─ hooks
├─ lib
├─ providers
├─ types
└─ utils
```
Note: Additional folders can be introduced based on the technical requirements.
## Components
Includes reusable custom components which are independent of the requirement or domain.

Example:
```
src
├─ components
│  ├─ app-header
│  ├─ breadcrumbs
│  ├─ data-list
│  ├─ download
│  ├─ generic-components
│  │  ├─ edit-components
```
## Features
Includes custom components developed based on a specific requirement.

Example:
```
src
├─ components
├─ features
│  ├─ about
│  ├─ accounts
│  ├─ contacts
│  ├─ email-templates
```
## Hooks
Includes custom developed hooks.

Example:
```
src
├─ components
├─ features
├─ hooks
│  ├─ notification-service-hook.ts
│  ├─ core-module-navigation-hook.ts
```
## Lib
Includes functionalities or data provided by encapsulating external libraries.

Example:
```
src
├─ components
├─ features
├─ hooks
├─ lib
│  ├─ automapper
│  ├─ network
│  ├─ router
```
 
> Example libraries: Automapper, Swagger-typescript-api, typesafe-routes
## Providers
Contains various provider components responsible for providing essential functionalities and data to other components of the application.

Example:
```
src
├─ components
├─ features
├─ hooks
├─ lib
├─ providers
│  ├─ auth-provider.tsx
│  ├─ query-provider.tsx
│  ├─ request-provider.tsx
```
## Types
Custom types and interfaces are included in this folder.

Example:
```
src
├─ components
├─ features
├─ hooks
├─ lib
├─ providers
├─ types
│  ├─ index.tsx
```
## Utils
Includes constants, helpers, validators and any other utilities.

Example:
```
src
├─ components
├─ features
├─ hooks
├─ lib
├─ providers
├─ types
├─ utils
│  ├─ constants.ts
│  ├─ formik-helper.ts
│  ├─ general-helper.ts
│  ├─ import-file-helper.ts
```
 
Naming guidelines
Directory naming
Kebab case naming convention is followed for any directory in the project.
Example:
 
File naming
Kebab case naming convention is followed for any custom file in the project.
Example:
 
Components
A component is grouped into a directory and every directory has a root file named index.tsx which includes the root component.

A directory can have multiple components grouped into folders.
Example:
 
Any supporting/sub component file can be named by the component name within the same directory.
Example:
 
Component name within the file is followed pascal case naming convention.
Examples:
 
 
Types/Interfaces
Pascal case naming convention is used for custom type/interface names.
Example:
 
Style files
Component specific style files are grouped in the same directory as the component.
Style files naming can follow below conventions:
Example:
 
Test files
Component specific test files are grouped in the same directory as the component.
Example:
 





