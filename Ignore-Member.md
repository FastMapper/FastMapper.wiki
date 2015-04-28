# Ignore Member (Type Adapter Configuration)

####Domain & DTOs

    public class Address
    {
        public int Id { get; set; }
        public string Street { get; set; }
        public string PostalCode { get; set; }
        public string City { get; set; }
        public string Country { get; set; }
    }

    public class AddressDTO
    {
        public int Id { get; set; }
        public string PostalCode { get; set; }
        public string City { get; set; }
        public string Country { get; set; }
    }


####Configure

    TypeAdapterConfig<Address, AddressDTO>
        .NewConfig()
        .IgnoreMember(dest => dest.PostalCode)
        .IgnoreMember(dest => dest.City);

####Data

    public Address GetAddress()
    {
        Address address = new Address() { 
            Id = 1, 
            Street = "Istiklal Cad.",
            PostalCode = "34000",
            City = "Istanbul", 
            Country = "Turkey"
        };

        return address;
    }


####Map

    var addressDto = TypeAdapter.Adapt<Address, AddressDTO>(GetAddress());

    // Result : 
    // addressDto.Id == 1
    // addressDto.PostalCode == null // Ignored
    // addressDto.City == null // Ignored
    // addressDto.Country == "Turkey"
