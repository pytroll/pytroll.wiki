=== Proposal for description of data formats/types ===

A format can be described uniquely with a triplet format-type-level.

 - '''format''' is the name of the format or set of conventions used to record the data in the file. Examples: HRPT, CHRPT, AHRPT, PDS
 - '''type''' is the type of the file where the data is recorded. Examples: binary, HDF4, HDF5, NetCDF


examples:

{{{
#!rst

+-----------+--------------+-------------------------+--------------------------------+
|  Format   |   Type       |   Level                 |    Notes                       |
+-----------+--------------+-------------------------+--------------------------------+
|HRPT       |Binary        |0                        |High resolution picture         |
|           |              |                         |transmission format             |
+-----------+--------------+-------------------------+--------------------------------+
|CHRPT      |Binary        |0                        |Color HRPT                      |
+-----------+--------------+-------------------------+--------------------------------+
|AHRPT      |Binary        |0                        |Advanced HRPT                   |
+-----------+--------------+-------------------------+--------------------------------+
|PDS        |Binary        |0                        |Production data set             |
+-----------+--------------+-------------------------+--------------------------------+
|EOS        |HDF4          |1b or 2                  |eg Modis lvl1 files             |
+-----------+--------------+-------------------------+--------------------------------+
|RDR        |HDF5          |0                        | S-NPP (output of RT-STPS)      |
+-----------+--------------+-------------------------+--------------------------------+
|SDR        |HDF5          |1b                       |                                |
+-----------+--------------+-------------------------+--------------------------------+
|Cadu       |Binary        |0                        |                                |
+-----------+--------------+-------------------------+--------------------------------+
|EPS        |Binary        |1a, 1b, or 2             |EPS native format               |
+-----------+--------------+-------------------------+--------------------------------+
|CF         |NetCDF        |anything                 |Pytroll output files            |
+-----------+--------------+-------------------------+--------------------------------+
|AAPP-HRPT  |Binary        |1b, 1c, 1d               |AAPP output files               |
+-----------+--------------+-------------------------+--------------------------------+
|GeoTIFF    |TIFF          |3                        |Pytroll tiff output files       |
+-----------+--------------+-------------------------+--------------------------------+
|NinjoTIFF  |TIFF          |3                        |Pytroll Ninjo tiff output files |
+-----------+--------------+-------------------------+--------------------------------+
|Raster     |PNG, JPG, ... |3                        |Raster image files              | 
+-----------+--------------+-------------------------+--------------------------------+

}}}

So when publishing we should advertise the data as something like EOS/HDF4/1B.

==== Current ZMQ topics at DMI ====

ZMQ topics for Pytroll messages:
 * For errors and warnings: '''`/alarm`'''
 * For new products (files): '''`/file-<format>-<level>[-<instrument>]`''',
   e.g '''`/file-HRPT-AAPP-1B-AVHRR`'''
 * For status information: '''`/status`''',
   e.g '''`/status/sat/polar/smb/level0`''', including a json object with e.g a level0 status field.
 * For general information: '''`/info`'''

==== Current ZMQ topics at SMHI ====

ZMQ topics for Pytroll messages:
'''`/<format>/<level>/`'''