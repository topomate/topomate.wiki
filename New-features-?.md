# More router options

```yaml
autonomous_systems:
  - asn: 10
    num_routers: 5
    routers:
      - router_num: 1
        hostname: 'MyRouter'
        router_id: '10.1.1.1'
      - router_num: 3
        hostname: 'TheThirdOne'
        router_id: '10.1.1.3'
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

