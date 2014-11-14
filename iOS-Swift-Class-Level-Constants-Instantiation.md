This tip is based on a solution at [StackOverflow](http://stackoverflow.com/a/24147830).

The solution is primarily about creating singletons. Add to that closure based instantiation and we have class level constants. Sample code that highlights the technique:

    struct Static {
        static var dateFormatter: NSDateFormatter = {() -> NSDateFormatter in

            let df = NSDateFormatter()
            df.timeStyle = .NoStyle
            df.dateStyle = .MediumStyle
            df.locale = NSLocale.currentLocale()
            return df

        }()

        static var contentFont: UIFont = UIFont.systemFontOfSize(18.0)
    }

Current technique relies on declaring the enclosing struct within the function where the constant will be used. Need to work out a solution for scenarios where:

1. The constant is used in multiple functions within the same class
1. The constant is used across functions in multiple classes