Case study results for [Blaze CSS](http://blazecss.com/) and SB's [web-boilerplate](https://github.com/smashingboxes/web-boilerplate) authentication module:

### Blaze CSS

Positives:
- Found the documentation to not be overwhelming.
- Doesn't feel like it's trying to do too much (like Bootstrap).
- Uses BEM and is very similar to how we structure our css files.
- Making a header and modal was very easy.
- Overriding was not hard.

Negatives:
- Not an obvious way to column.
- Nothing goes very far. It'd be nice if, for instance, there were options to increase the width of buttons. There's only one level of padding no matter what.
- Cannot position things easily. If you want something higher, you have to write in the styles yourself.
- Have to override things to get very basic styles such as wanting a different background color.
- Makes it somewhat confusing about naming components. For instance, if you have a heading you want to create, you can't call the class `.c-heading` because that's already taken by blaze. So your heading now has to take a different name.

If you use Blaze, you should know that it's:
- Organized differently. For instance, "utilities" is at level 5 in the CSS order. It also uses "utilities" in a different sense. In fact, you may not even want to use their utilities. Their use is very contradictory to the class naming we do at SB (has a very "mixin" feel).
- An npm package. Install it and include `import 'blaze';` at the top of any component that uses its styles.
- Difficult to grid out a column. If you need a column, you'll either have to write your own styles or refrain from using html tags such as `label`.

### Web Boilerplate Authentication Module

It's worth noting that I may not be using this as intended. I need to speak with Greg to be sure. The purpose was to treat this as a node module where you just import what you need but _I_ can't get it to work in that manner.

Positives:
- **Will probably only take 1-2 days to get all of register, signIn, signOut, forgotPassword, and resetPassword working and styled in your app.**
- Actions, reducers, and the store do not have to be modified at all.
- If you're okay with violating the "module" paradigm then using this should be really easy.

Negatives:
- Still have to modify the params, tags, and styles in the components.
- Have to modify the service for any changes in endpoints.
- It doesn't use Immutable and may require a major override of the modules to use Immutable. I would need to try to include Immutable to get a better idea of what would all need to be done.
- I don't know how to get your user, who just followed the registration confirmation link, signed in upon entering the site.

If you use the authentication modules, you should know that it's:
- Not really working with `cloneElement`. So if you want to pass children into your authentication modules component, you can't use anything that needs props. I think this will change but I'm just not sure how to get it working right now.
- I found the _easiest_ way of using our modules is to:

1. Include the authentication modules components you need to use, such as `Register`, in your components. Pass `location` and `router` to the component.

```
        <div className="c-card__body">
          <h5 className="c-heading">sign up with email</h5>
          <RegisterModule location={location} router={router}>
            <div className="c-form-field">
              <div className="c-form-field__title">Username</div>
              <input name="user_name" type="text" />
            </div>
          </RegisterModule>
        </div>

```
2. Have the router use the component you created in `/src` (the one that's housing `RegisterModule`).

```
import Register from './components/authentication/Register';

...

      <Route path="/register" component={Register} />
```

3. Go into the `Register` component in `/modules` to style the fields and to change params that will be passed to the actions.
