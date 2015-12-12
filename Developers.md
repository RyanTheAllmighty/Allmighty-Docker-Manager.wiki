This page is intended to explain some of the things in Allmighty Docker Manager than may interest developers or those digging into the source code and wanting to know more.

## Debug logging
Debug logging can be enabled on the setting.json [logging section](settings#logging) and a debugLevel can be set to provide more or less verbosity to Allmighty Docker Manager's debug logging.

A number between 1 and 5 should be picked, where 1 is the least verbose and 5 is the most verbose.

The different levels of debug levels may not be any different from each other in most cases, but 5 will always be very noisy in comparison to the rest as it will contain benchmarking information about how long things are taking when running commands.