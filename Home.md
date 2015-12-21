Welcome to the ApiMethod wiki!

This 2 files are really simple to use.
They just need to be drag and drop in the xcode project. After that, add the ApiMethod.h to yours files.

The method:
-(NSDictionary *) ApiMethodReturnNSDictionaryForOption:(NSString *)option ForTheURL:(NSString *) url_str WithContent:(NSString *)data

is if you want to return the JSon Object.

The method:
-(NSHTTPURLResponse *) ApiMethodReturnNSHTTPURLResponseForOption:(NSString *)option ForTheURL:(NSString *) url_str WithContent:(NSString *)data

is if you want to return the NSHTTPURLResponse, for exemple if you want to know the HTTP code of the response.

If the method is a GET method or whatever which doesn't need a content, just send NULL.