# List and Arrays

####Domain & DTOs

    public class Customer
    {
        public int Id { get; set; }
        public string Name { get; set; }
        public decimal? Credit { get; set; }
        public DateTime CreateDate { get; set; }
    }

    public class CustomerDTO
    {
        public int Id { get; set; }
        public string Name { get; set; }
        public decimal? Credit { get; set; }
    }

####Data

    public List<Customer> GetCustomers()
    {
        Customer customer = new Customer()
        {
           Id = 1,
           Name = "John Doe",
           Credit = 234.7m,
           CreateDate = DateTime.Now
        };

        var customerList = new List<Customer>(){ customer };

        return customerList;
    }

####Mapping

    var customers = GetCustomers();

    var customerDtoList = TypeAdapter.Adapt<List<Customer>, List<CustomerDTO>>(customers);

    // Result:
    // customerDtoList.Count == 1
    // customerDtoList[0].Id == 1
    // customerDtoList[0].Name == "John Doe"
    // customerDtoList[0].Credit == 234.7m

Or

    var customerDtoArray = TypeAdapter.Adapt<List<Customer>, CustomerDTO[]>(customers);

    // Result:
    // customerDtoArray.Length == 1
    // customerDtoArray[0].Id == 1
    // customerDtoArray[0].Name == "John Doe"
    // customerDtoArray[0].Credit == 234.7m