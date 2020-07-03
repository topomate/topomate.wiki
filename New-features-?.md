# More router options

```yaml
autonomous_systems:
  - asn: 10
    num_routers: 5
    routers:
      - router_num: 1
        hostname: 'MyRouter'
        router_id: '10.1.1.1'
        static_routes:
          - ip: '192.168.10.0/24'
            next_hop:
              - type: internal
                router: 2
      - router_num: 3
        hostname: 'TheThirdOne'
        router_id: '10.1.1.3'
        static_routes:
          - ip: '192.168.10.0/24'
            next_hop:
              - type: external
                as: 20
                router: 3
```

# BGP options

```yaml
autonomous_systems:
  - asn: 10
    num_routers: 5
    bgp:
      send_communities: [12, 24]
```

# OSPF areas

```yaml
autonomous_systems:
  - asn: 10
    igp: 'ospf'
    routers:
      - router_num: 1
        hostname: 'MyRouter'
        router_id: '10.1.1.1'
        ospf_area: 3
```

or

```yaml
autonomous_systems:
  - asn: 10
    igp: 'ospf'
    ospf:
      - area: 0
        routers: [1,4]
      - area: 2
        routers: [2,3,5]
```

# Configuration items (route-maps, ...)

## BGP communities lists

```yaml
bgp_communities_lists:
  standard:
    - name: SOME_LIST
      deny: ['10:500', '10:100']
      permit: all
  extended:
    - name: FOOBAR
      ...
```

## Route-maps

```yaml
route-maps:
  - name: SOME_RM
    rules:
      - action: permit
        order: 10
        match:
          community_list: SOME_LIST
      - action: deny
        order: 5
        match:
          community_list: FOOBAR

  - name: TAG_PROVIDER_IN
    rules:
      - action: permit
        order: 10
        communities:
          - value: '20:100'
            additive: true
```