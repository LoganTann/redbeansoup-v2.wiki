# The dashboard

Following command will build the front-end and start the backend (but not the bot)

```powershell
$ deno run --import-map import_map.json --allow-all mod.ts --start-dashboard-only
```

## Back-end

The back-end uses [Aqua](https://deno.land/x/aqua) to create the server. **Its source code is located in the `web-back/` folder**

It also uses [denodb](https://deno.land/x/denodb) as ORM. **Every code related to database is located in the `database/` folder**

The DBMS used is [SQLite](https://sqlite.org) and the database file is located at `database/db.sqlite`.

As the backend is a young project, it is subject to [many issues](https://github.com/l2ig/aqua/issues/created_by/LoganTann) that may impact existing features. Fortunately, the team behind this project is pretty reactive.

I use [Insomnia](https://insomnia.rest/) to make requests to the server during the development.  
Therefore, I export my project file occasionnaly in the [Insomnnia.json](Insomnia.json) file; so import it to quickly try and test all routes.

To disable the discord bot startup (ie. start only aqua), add the `--start-dashboard-only` flag.

## Front-end

The front-end works using the VueJs framework (version 3). As a vue2 enthousiast, I'm using the Option API instead of the Composition API ! **Source code is located in the `web-back/` folder**

This library embeds [vno](https://deno.land/x/vno@1.5.1) to convert all files into a single bundle (build.js).

This library cumulates many horrible flaws :  
- Multiple bugs, especially for SPA front-end like mine (eg: no vue router, empty css leads to build failure, ES6 template strings cannot be used).  
  Some of them are quickfixed using patches you might see in the `/web-front/build.ts` and the main template file.
- No issues sections in their github page
- Discontinued (no activity since 2021)

Currently, **the front-end is bundled only when the `--start-dashboard-only` flag is set**, so don't forget to run it at first time.

### Front-end directory structure

- `components/` - Here are stored all .vue template files. The bot watches the filesystem on this folder to restart the bundling process when you edit some components.
- `public/` - static section. Index.html is the entrypoint and relies on `build.js` and `style.css` in order to work. Declare here all dependancies.
- `router/router.js` - Declare here routes. Due to a dependancy resolution issue, you will have to import all required components into the `App.vue` file.
- `App.vue` - Entrypoint component
- `build.js` - The script that bundles the vue files into a javascript file suitable for vue's browser version.
- `vno.config.json` - Useless file (that shouldn't be removed though -- Otherwise, vno will crash).
