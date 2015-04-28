# Custom Mapping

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
        public string CityCountry { get; set; }
        public string FullAddress { get; set; }
    }

####Configure

    TypeAdapterConfig<Address, AddressDTO>
        .NewConfig()
        .MapFrom(dest => dest.CityCountry, 
                src => string.Format("{0}, {1}", src.City, src.Country))
        .MapFrom(dest => dest.FullAddress, 
                src => string.Format("{0}, {1}, {2}", src.Street, src.City, src.Country)
        );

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

####Mapping

    var addressDto = TypeAdapter.Adapt<Address, AddressDTO>(GetAddress());

    // Result : 
    // addressDto.Id == 1
    // addressDto.CityCountry == "Istanbul, Turkey"
    // addressDto.FullAddress == "Istiklal Cad., Istanbul, Turkey"