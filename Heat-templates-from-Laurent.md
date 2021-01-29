### BGP, sub-interface and vSRX configurations

### Links
* https://ssd-git.juniper.net/sre/vepc-end2end-test
* https://ssd-git.juniper.net/sre/vepc-end2end-test/-/blob/master/vepg-heat-templates/vsfo_cp_bgp.yaml.j2
* https://ssd-git.juniper.net/sre/vepc-end2end-test/-/blob/master/vepg-config-files/vsfo_cp_config.txt.j2
* https://ssd-git.juniper.net/sre/vepc-end2end-test/-/tree/master/vsrx

### Cmd
```sh
source /home/stack/overcloudrc
openstack stack create -t vsrx.yaml -e vsrx.env vsrx-test1
```

```j2
// {#
   BGPaaS sessions for Control Plane
#}

{% for i in range( NB_VSFO_CP_NODES|int ) %}
{% for j in range( NB_VSFO_CP_EXT_NIC ) %}
{% for k in range( NB_VSFO_CP_SIGIF ) %}
  BGP_VSFO-{{ i+1 }}_EXT-{{ j+1 }}_TAGGED-{{ VLAN_SIG + k }}:
    depends_on: [VSFO-{{ i+1 }}_VSFO-{{ i+1 }}_EXT-{{ j+1 }}_TAGGED-{{ VLAN_SIG + k }}, BFD_HEALTH_CHECK]
    properties:
      autonomous_system: {{ VNF_BGP_AS }}
      bgpaas_ip_address: {{ i+1 }}1.{{ ((VLAN_SIG + k) / 100)|int }}.{{ ((VLAN_SIG + k) % 100) }}.3
      bgpaas_session_attributes:
        bgpaas_session_attributes_address_families:
          bgpaas_session_attributes_address_families_family: [inet]
        bgpaas_session_attributes_as_override: true
      name: BGP_VSFO-{{ i+1 }}_EXT-{{ j+1 }}_TAGGED-{{ VLAN_SIG + k }}
      virtual_machine_interface_refs:
      - {get_resource: VSFO-{{ i+1 }}_VSFO-{{ i+1 }}_EXT-{{ j+1 }}_TAGGED-{{ VLAN_SIG + k }}}
    type: OS::ContrailV2::BgpAsAService

{% endfor %}
{% endfor %}
{% endfor %}

{#
   BGPaaS sessions for VSFO Control Plane - shared radius + APN dedicated radius...
#}

{% for i in range( NB_VSFO_CP_NODES|int ) %}
{% for j in range( NB_VSFO_CP_EXT_NIC ) %}
{% for k in range( NB_APN_RADIUS + 1 ) %}

  BGP_VSFO-{{ i+1 }}_EXT-{{ j+1 }}_TAGGED-{{ VLAN_RADIUS + k }}:
    depends_on: [VSFO-{{ i+1 }}_VSFO-{{ i+1 }}_EXT-{{ j+1 }}_TAGGED-{{ VLAN_RADIUS + k }}, BFD_HEALTH_CHECK]
    properties:
      autonomous_system: {{ VNF_BGP_AS }}
      bgpaas_ip_address: {{ i+1 }}1.{{ ((VLAN_RADIUS + k) / 100)|int }}.{{ ((VLAN_RADIUS + k) % 100) }}.3
      bgpaas_session_attributes:
        bgpaas_session_attributes_address_families:
          bgpaas_session_attributes_address_families_family: [inet]
        bgpaas_session_attributes_as_override: true
      name: BGP_VSFO-{{ i+1 }}_EXT-{{ j+1 }}_TAGGED-{{ VLAN_RADIUS + k }}
      virtual_machine_interface_refs:
      - {get_resource: VSFO-{{ i+1 }}_VSFO-{{ i+1 }}_EXT-{{ j+1 }}_TAGGED-{{ VLAN_RADIUS + k }}}
    type: OS::ContrailV2::BgpAsAService

{% endfor %}
{% endfor %}
{% endfor %}

```