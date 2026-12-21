Ownership is one of two assignment file formats, the other being [Editor](https://github.com/lennycolton/vatglasses-data/wiki/Editor-Data-Format). It forms part of the [Dynamic](https://github.com/lennycolton/vatglasses-data/wiki/Dynamic-Data-Format) data format.

### Basic Data
`name` - String - Name of this assignment file. Displayed on the VATGlasses admin panel. Supports HTML formatting tags.
`description` - String - Description of this data set. Displayed on the VATGlasses admin panel. Supports HTML formatting tags.
`type` - _Optional_ String - Must be set as `"type": "ownership"`. `"ownership"` is also the default value if this field is omitted.

### Airspace
List of all controlled sectors and their ownership hierarchies.

`airspace` - Object of Arrays (Key - String - used to define airspace in `airspace.json` file, via `airspace` entry keys.)
  - Value - Array of Strings - ID of owning positions (in descending order of priority) in top-level `positions` array.
    - Positions from other data sets can be referenced in the format `country/position`, where `position` is defined in the `country` data set.

### Airports
List of all controlled airports and their ownership hierarchies.

`airports` - Object of Objects (Key - String - ICAO code of airport)
  - `default` - _Optional_ Boolean (assumed `true` if omitted) - Auto-assign the default APP/DEP controllers (above TWR) for this airport (DEP > F_APP/D_APP/A_APP > APP).
  - `topdown` - _Optional_ Array of Strings - ID of owning positions (Above TWR, in descending order of priority) in top-level `positions` array.
    - Positions from other data sets can be referenced in the format `country/position`, where `position` is defined in `country.json`.
  - `sector` - _Optional_ String - ID of owning sector. That sector's owning position will also own this airport.
  - `major` - _Optional_ String - ID of another `airports` entry in this file, whose ownership order (above TWR) should be followed if this airport's ownership order is exhausted. Several airports can be chained into a hierarchy in this fashion.

If multiple types of ownership are defined, they will be prioritised in descending order, according to the above list.