
--
    /// <summary>
    /// The OdinSearch class Search Threads use this class to send output/communications to your code.
    /// </summary>
    public abstract class OdinSearch_OutputConsumerBase : IDisposable
    {

-----

      
        protected bool ArgCheck(string RequiredArg)
        {
            if (RequiredArg == null)
                return true;
            else
                return CustomParameters.Keys.Contains(RequiredArg);
        }

        /// <summary>
        /// Return if these strings are in our custom argument list
        /// </summary>
        /// <param name="RequiredArgs"></param>
        /// <returns></returns>
        protected bool ArgCheck(string[] RequiredArgs)
        {
            if (RequiredArgs.Length == 0)
            {
                return true;
            }
            foreach (string s in RequiredArgs)
            {
                if (!ArgCheck(s))
                {
                    return false;
                }
            }
            return true;
        }

      
       


        


        /// <summary>
        /// Custom arguments are stored here.  Should they require a call to Dipose when done, implement Dispose in your subclass to do this.
        /// </summary>
        protected readonly Dictionary<string, object> CustomParameters = new();
        public bool Disposed { get; protected set; }
        /// <summary>
        /// For Future. Set if you want the WasNotMatched called for each time. This does NOTHING Currently.
        /// </summary>
        public bool EnableNotMatchCall = false;
        /// <summary>
        /// This is set by the <see cref="AllDone"/> to be true when called.
        /// </summary>
        public bool SearchOver = false;
        /// <summary>
        /// Base routine increments this by 1 on each call
        /// </summary>
        public UInt128 TimesMatchCalled = 0;
        /// <summary>
        /// Base routine increments this by 1 on each call
        /// </summary>
        public UInt128 TimesNoMatchCalled = 0;
        /// <summary>
        /// Base routine increments this by 1 on each call
        /// </summary>
        public UInt128 TimesBlockCalled = 0;
        /// <summary>
        /// Base routine increments this by 1 on each call
        /// </summary>

        public UInt128 TimesMessageCalled = 0;
     


