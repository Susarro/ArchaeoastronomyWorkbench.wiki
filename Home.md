Archaeoastronomy Workbench is a software that:

* Provides geodesic, statistical and ghraphical tools for the study of the astronomical meaning of alignments recognised in archaeological sites either in relation to landscape or to the orientation of their structures and elements.

* Allows to get the temporal evolution of equatorial (DE and AR) and horizontal (A and h) coordinates of Sun, Moon, the planets visible to the naked eye (Mercury, Venus, Mars, Jupiter and Saturn) and some stars included in a catalogue in a graphical and numeric way.

* Allows to calculate the date of heliacal and acronic risings and settings of the stars included a catalogue.

* Allows to calculate two lunisolar archaeoastronomical targets: (a) the date of the first or last Moon since the occurrence of a solstice, equinox or cross-quarter festival [1]. (b) The date of coincidence in azimuths of the setting Sun and the full Moon, named Spring Full Moon or "Megalithic equinox" [2].

* Allows to calculate the coincidence in altitude of a planet and a star in the rising or in the setting. Its aim is to resolve the coincidence in altitude of Saturn and Aldebaran accounted by Plutarch in De Facie in Orbe Lunae, 26: "Now when at intervals of thirty years the star of Cronus, which we call ‘Splendent’ but they, our author said, call ‘Nightwatchman,’ enters the sign of the Bull, they, having spent a long time in preparation for the sacrifice and the [expedition]" [3].

* Allows to calculate the dates of occurrence of solstices, equinoxes and cross-quarter festivales for a given year.

Archaeoastronomy Workbench application needs at least a 1.8 Java Runtime Environment (JRE) wich can be downloaded from [here](https://java.com/es/download/). 

Its deployment is done in Openshift from this [link](http://archaeoastronomyworkbench-asturiense.rhcloud.com/asturiense/index.html) 

As it is deployed using Java Web Start it needs to be signed. For this reason a key and a public certificate was created to be imported onto machines that should trust me. The procedure to import this certificate is as follows:

In MS Windows open the [java Control Panel](https://docs.oracle.com/javase/7/docs/technotes/guides/jweb/jcp/jcp.html), navigate to Security -> Manage Certificates, select Certificate Type: “Signer CA”  and import the *.csr certificate that can be obtained from [here](http://archaeoastronomyworkbench-asturiense.rhcloud.com/asturiense/AsturienseStore.csr).

Also you would need to add http://archaeoastronomyworkbench-asturiense.rhcloud.com/asturiense/ to the Exception Site list.

# Reference

[1]  GONZÁLEZ GARCÍA, C., COSTA FERRER, L., BELMONTE, J. A., Solarist vs Lunatics: modelling patterns in megalithic astronomy, Lights and Shadows in Cultural Astronomy, 2007, pp. 23-30; ODEH, M. SH., New Criterion for Lunar Crescent Visibility, Experimental Astronomy, 18, 2004, pp. 39-64

[2] MARCIANO DA SILVA, C, The Spring Full Moon, Journal for History of Astronomy, v. 3, 4, pp. 475-478

[3] GONZÁLEZ, M.A., [La era de Saturno](http://asturiense.blogspot.com.es/2015/08/la-era-de-saturno_10.html), Asturiensis Prouincia Indigena, 2015