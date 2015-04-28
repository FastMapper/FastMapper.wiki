# Max Depth

####Domain & DTOs

    public class Source
    {
        public int Level { get; set; }
        public IList<Source> Children { get; set; }
        public Source Parent { get; set; }
    
        public Source(int level)
        {
            Children = new List<Source>();
            Level = level;
        }

        public void AddChild(Source child)
        {
            Children.Add(child);
            child.Parent = this;
        }
    }

    public class Destination
    {
        public int Level { get; set; }
        public IList<Destination> Children { get; set; }
        public Destination Parent { get; set; }
    }

####Configure

    TypeAdapterConfig<Source, Destination>
        .NewConfig()
        .MaxDepth(3);


####Data

    public Source GetSource()
    {
        var nest = new Source(1);
    
        nest.AddChild(new Source(2));
        nest.Children[0].AddChild(new Source(3));
        nest.Children[0].AddChild(new Source(3));
        nest.Children[0].Children[1].AddChild(new Source(4));
        nest.Children[0].Children[1].AddChild(new Source(4));
        nest.Children[0].Children[1].AddChild(new Source(4));

        nest.AddChild(new Source(2));
        nest.Children[1].AddChild(new Source(3));

        nest.AddChild(new Source(2));
        nest.Children[2].AddChild(new Source(3));

        return nest;
    }

####Mapping

    var dest = TypeAdapter.Adapt<Source, Destination>(GetSource());

    // Result : 
    Assert.IsNotNull(dest);
    Assert.IsTrue(dest.Children.Count == 3);
    Assert.IsTrue(dest.Parent == null);
    Assert.IsTrue(dest.Level == 1);