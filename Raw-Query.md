With this client, you can do some raw queries directly . 

## Raw Query Example
To do this, you need to init your controller, then retrieve the axiosInstance of the controller ( with some addons, authentications and more ) .
```typescript
const controller = new Controller({
    username: process.env.TEST_UNIFIOS_USERNAME || '',
    password: process.env.TEST_UNIFIOS_PASSWORD || '',
    url: process.env.TEST_UNIFIOS_URL || 'https://unifi',
    strictSSL: false
});

await controller.login();

//exemple of a raw request to the controller
// I want to call : https://unifi/api/users/self to get informations about mySelf
const mySelf = await controller.getInstance().get('/api/users/self');

// exemple of a raw request to a site
// I want to get sysinfo for the default site, so the request on my UDM pro is : https://unifi/proxy/network/api/s/default/stat/sysinfo
// I get the "default" site
const defaultSite = (await controller.getSites()).find((s) => s.name === 'default');
// I call /stat/sysinfo ... The instance will automaticaly transform for the correct url, and set the params .
const sysInfo = await defaultSite?.getInstance().get('/stat/sysinfo');
```

## Request Options
for the default options, you can check the [axios documentation](https://github.com/axios/axios#request-config)
```typescript
{
    /**
     * the APIVersion
     */
    apiVersion?: number;
    /**
     * the current site selected
     */
    site?: string;
    /**
     * the namespace of the proxy part
     * default network
     */
    proxyNamespace?: proxyNamespace;
    /**
     * add the /api in the URL ? or maybe the wss ?
     */
    apiPart?: string | boolean;

    urlParams?: Record<string, string>;
}
```

### apiVersion

The ApiVersion is the version of the api endpoint . 
It Change some little things : 
- `/s/<site>` become `/site/<site>` on apiVersion v2
- version in url are like `/v2/api` or `/api/v2` depending of the namespace

### site

The current site to use, is will prefix the url with `/s/<site>` or `/site/<site>`

### proxyNamespace

The current namespace used by the proxy . Corresponding to the "app" in general, things like : 

 - network
 - access
 - led

Full list [here](https://thib3113.github.io/unifi-client/enums/EProxyNamespaces.html)

### apiPart

this option took multiple parameters : 
 - `false` : will totaly disable this part of the url
 - `true`  : will add `/api`
 - custom-string : will add `/custom-string` 

if the url builded use websockets mode, the apiPart will be `/wss`

### urlParams

Urls params is an object on type `Record<string, string>` ( an object with string keys, and string values ) . 

This can be reused in url, for example : 
```typescript
axios.get(`http://unifi/:foo`, {
  urlParams: {
    foo: "bar"
  }
})

// will produce url : http://unifi/bar
```

To see some examples and corresponding configurations, you can read tests files : [unifios](https://github.com/thib3113/unifi-client/tree/main/tests/datas/urlBuilder/unifios-urls.json) / [non unifios](https://github.com/thib3113/unifi-client/tree/main/tests/datas/urlBuilder/not-unifios-urls.json)