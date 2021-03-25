# License Plates
You should send the plate information in the form of a byte stream not longer than 1000 characters in this format:
> > `{
> >     "VehicleType": "", //String, seadan, SUV, motorcycle, etc
> >     "LicensePlate": "", //String, ABC123
> >     "LicensePlateConf": float between 0 and 1,
> >     "Make": "", //String
> >     "Model": "", //String
> >     "Color": "", //String
> >     "State": "", //String, Two letter state/region or country region: USASC or SC
> >     "Status": "", //String, can be "in" or "out"
> >     "TimeStamp": "" //long integer representing the time in ms since 1970. The String "now" is also accepted and the time of database entry is used
> > }`
***

## Example
{
    "VehicleType": "Sedan",
    "LicensePlate": "ABC123",
    "LicensePlateConf": 0.954,
    "Make": "Jeep",
    "Model": "CJ",
    "Color": "White",
    "State": "SC",
    "Status": "out",
    "TimeStamp": "1614638840553"
}