> (Payload Info, Test Data Info)
> (Queue Info)
> (Validation Info)

JSON:
`[
  {
    "Step":1,
    "Type" : "Payload",
    "Details":{
      "Payload_Name" : "BSIWFT_Template.txt",
      "Test_Data_File" : "ABC_Excel.xlsx"
    }
  }
  {
    "Step":2,
    "Type" : "Queue",
    "Details":{
      "Queue_Name" : "BSWIFT_MQ",
      "Cert_KeyStore" : "Cert1",
      "Cert_TrustStore" : "Cert2"
    }
  }
  {
    "Step":3,
    "Type" : "Validations",
    "Details":{
      "Validation_File" : "BSWIFT_Valdiations.xlsx",
      "DB_Info" : "DB_Name",
    }
  }
]`