Vectorize a raster image:

        ParameterBlockJAI pb = new ParameterBlockJAI("Vectorize");
        pb.setSource("source0", image);
        RenderedOp dest = JAI.create("Vectorize", pb);

        // retrieve the vectors
        Collection<Polygon> polys = (Collection<Polygon>) dest.getProperty(VectorizeDescriptor.VECTOR_PROPERTY_NAME);