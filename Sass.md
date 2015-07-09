Sass isn’t hard to learn, but it isn’t easy to set up within your app if you’ve never seen it done before. Checking out the pre-generated angular-fullstack structure gives you a starting point for reading code and understanding how to use Sass.

If you have no familiarity with Sass, start at their basics guide.

I started by inspecting the banner, finding it’s color (#4393B9), and ctrl-F’ing that in my editor. I found a file called main.scss that contained this color. I also noticed a high level file called app.scss that included the line 


    @import 'main/main.scss';


and the comment

    // Component styles are injected through grunt
    // injector

This fills me in on the structure of the stylesheets and what happens to them to allow them to be expressed on my site.