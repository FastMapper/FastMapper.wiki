# Flattening

####Domain & DTOs

    public class Address
    {
        public int Id { get; set; }
        public string Street { get; set; }
        public string City { get; set; }
        public string Country { get; set; }
    }

    public class Customer
    {
        public int Id { get; set; }
        public string Name { get; set; }
        public decimal? Credit { get; set; }
        public Address Address { get; set; }

        public string GetFullAddress()
        {
               return string.Format("{0} / {1}", this.Address.City, this.Address.Country);
        }
    }

    public class CustomerDTO
    {
        public int Id { get; set; }
        public string Name { get; set; }
        public string AddressCity { get; set; }
        public string FullAddress { get; set; }
    }


####Data

    public Customer GetCustomer()
    {
        Customer customer = new Customer(){
            Id = 5,
            Name = "John Doe",
            Address = new Address(){ City = "New Jersey", Country = "USA" }
        };

        return customer;
    }


####Mapping

    var customerDto = TypeAdapter.Adapt<Customer, CustomerDTO>(GetCustomer());

    // Result : 
    // customerDto.Id == 5
    // customerDto.Name == "John Doe"
    // customerDto.AddressCity == "New Jersey"
    // customerDto.FullAddress == "New Jersey / USA"