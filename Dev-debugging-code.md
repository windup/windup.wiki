SoutPipe for Gremlin queries debugging

    private static class SoutPipe implements PipeFunction
    {
        private final GraphContext grCtx;
        private final Class<? extends WindupVertexFrame> frameType;

        private SoutPipe(GraphContext context, Class<? extends WindupVertexFrame> frameType)
        {
            this.grCtx = context;
            this.frameType = frameType;
        }

        @Override
        public Vertex compute(Object argument)
        {
            System.out.println(grCtx.getFramed().frame((Vertex)argument, frameType).toPrettyString());
            return (Vertex)argument;
        }
    };