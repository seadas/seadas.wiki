Vectorize a raster image:

        ParameterBlockJAI pb = new ParameterBlockJAI("Vectorize");
        pb.setSource("source0", image);
        RenderedOp dest = JAI.create("Vectorize", pb);

        // retrieve the vectors
        Collection<Polygon> polys = (Collection<Polygon>) dest.getProperty(VectorizeDescriptor.VECTOR_PROPERTY_NAME);
       ParameterBlockJAI pb = new ParameterBlockJAI("Vectorize");
        pb.setSource("source0", this.colorBarImage);
        RenderedOp dest = JAI.create("Vectorize", pb);
       Collection<Polygon> polys = (Collection<Polygon>)dest.getProperty(VectorizeDescriptor.VECTOR_PROPERTY_NAME);

***

Example code from "ShowColorBarLayerAction" class:

       ParameterBlockJAI pb = new ParameterBlockJAI("Vectorize");
        pb.setSource("source0", this.colorBarImage);
        RenderedOp dest = JAI.create("Vectorize", pb);
       Collection<Polygon> polys = (Collection<Polygon>)dest.getProperty(VectorizeDescriptor.VECTOR_PROPERTY_NAME);

***

To list all of the registered JAI  operators from within SeaDAS:

        OperationRegistry or = JAI.getDefaultInstance().getOperationRegistry();
        String modeName = "rendered";
        String[] descriptorNames;
        for (String name : or.getDescriptorNames(modeName)) {
            System.out.println(name);
        }