### BGP, sub-interface and vSRX configurations

### Links
* https://ssd-git.juniper.net/sre/vepc-end2end-test
* https://ssd-git.juniper.net/sre/vepc-end2end-test/-/blob/master/vepg-heat-templates/vsfo_cp_bgp.yaml.j2
* https://ssd-git.juniper.net/sre/vepc-end2end-test/-/blob/master/vepg-config-files/vsfo_cp_config.txt.j2
* https://ssd-git.juniper.net/sre/vepc-end2end-test/-/tree/master/vsrx
* Env: https://ssd-git.juniper.net/sre/vepc-end2end-test/-/blob/master/vepg-heat-templates/common-vars.yaml
* Template gen file using the above env: https://ssd-git.juniper.net/sre/vepc-end2end-test/-/blob/master/vepg-heat-templates/vepg_ht_generation.yaml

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

```j2
#junos-config - vEPC VSFO Control Plane

system {
    root-authentication {
        encrypted-password "{{ ENCRYPTED_ROOT_PWD }}";
    }
    login {
        user admin {
            uid 2000;
            class super-user;
            authentication {
                encrypted-password "{{ ENCRYPTED_ROOT_PWD }}";
            }
        }
    }
    host-name vsfo_cp-{{ VSFO_ID }} 
    services {
        ssh {
            root-login allow;
        }
        web-management {
            http {
                interface fxp0.0;
            }
        }
    }
    syslog {
        file messages {
            any any;
        }
    }
}

security {
    forwarding-options {
        family {
            inet6 {
                mode packet-based;
            }
            mpls {
                mode packet-based;
            }
            iso {
                mode packet-based;
            }
        }
    }
}

interfaces {
    fxp0 {
        unit 0 {
            description "vSRX OOB Management interface";
            family inet {
                address {{ OOB_NET_PREFIX }}.{{ 100 + VSFO_ID|int }}/24;
            }
        }
    }
    ge-0/0/0 {
        unit 0 {
            description "vEPC VSFO CP BP interface";
            family inet {
                address {{ BP_IP_ADD_PREFIX }}.{{ 100 + VSFO_ID|int }}/16;
            }
        }
    }
{% for n in range( NB_VFAB ) %}
    ge-0/0/{{ n+1 }} {
        unit 0 {
            description "vEPC VSFO CP VFAB {{ n+1 }} interface";
            family inet {
                address {{ VFAB_BEG_PREFIX }}.{{ VFAB_MID_PREFIX + n }}.{{ 100 + VSFO_ID|int }}/{{ VFAB_LEN }};
            }
        }
    }
{% endfor %}
{% for j in range( NB_VSFO_CP_EXT_NIC ) %}
    ge-0/0/{{ NB_VFAB+1 + j }} {
        flexible-vlan-tagging;
        native-vlan-id 1;
        unit 0 {
            description "vEPC VSFO CP EXT {{ j+1 }} - ROOT interface";
            vlan-id 1;
            family inet {
                address 172.2{{ VSFO_ID }}.{{ j+1 }}.3/24;
            }
        }
{#
   VSFO Control Plane SubIfs - O&M, Sig_CN, Media_CN, ....
#}
{% for k in range( NB_VSFO_CP_SIGIF ) %}
        unit {{ VLAN_SIG + k }} {
            description "vEPC VSFO CP EXT {{ j+1 }} - O&M, Sig_CN, Media_CN sub-interface";
            vlan-id {{ VLAN_SIG + k }};
            family inet {
                address {{ VSFO_ID }}{{ j+1 }}.{{ ((VLAN_SIG + k) / 100)|int }}.{{ ((VLAN_SIG + k) % 100) }}.3/29;
            }
        }
{% endfor %}
{#
   VSFO Control Plane SubIfs - shared radius + APN dedicated radius...
#}
{% for k in range( NB_APN_RADIUS + 1 ) %}
        unit {{ VLAN_RADIUS + k }} {
            description "vEPC VSFO CP EXT {{ j+1 }} - shared radius + APN dedicated radius sub-interface";
            vlan-id {{ VLAN_RADIUS + k }};
            family inet {
                address {{ VSFO_ID }}{{ j+1 }}.{{ ((VLAN_RADIUS + k) / 100)|int }}.{{ ((VLAN_RADIUS + k) % 100) }}.3/29;
            }
        }
{% endfor %}
    }
{% endfor %}
    lo0 {
        unit 0 {
            description "vEPC VSFO CP BP - OSPF LoopBack";
            family inet {
                address {{ BP_L0_IP_PREFIX }}.{{ VSFO_ID|int }}/32;
            }
        }
{% for k in range( NB_VSFO_CP_SIGIF ) %}
        unit {{ VLAN_SIG+k }} {
            description "vEPC VSFO CP Sig {{ VLAN_SIG+k }} Loopback";
            family inet {
                address {{ VSFO_ID }}1.{{ ((VLAN_SIG + k) / 100)|int }}.{{ ((VLAN_SIG + k) % 100) }}.255/32;
            }
        }
{% endfor %}
{% for k in range( NB_APN_RADIUS + 1 ) %}
        unit {{ VLAN_RADIUS+k }} {
            description "vEPC VSFO CP Radius {{ VLAN_RADIUS+k }} Loopback";
            family inet {
                address {{ VSFO_ID }}1.{{ ((VLAN_RADIUS + k) / 100)|int }}.{{ ((VLAN_RADIUS + k) % 100) }}.255/32;
            }
        }
{% endfor %}
    }
}

policy-options {
    policy-statement REDISTRIBUTE_TO_BGP {
        term direct_to_bgp {
            from {
                protocol direct;
                route-filter 0.0.0.0/0 prefix-length-range /32-/32;
            }
            then accept;
        }
    }
}

routing-instances {
{% for k in range( NB_VSFO_CP_SIGIF ) %}
    sig_{{ VLAN_SIG + k }}_vpn {
        instance-type virtual-router;
        description "Signaling VEPC VPN - {{ VLAN_SIG + k }}";
{% for j in range( NB_VSFO_CP_EXT_NIC ) %}
        interface ge-0/0/{{ NB_VFAB+1 + j }}.{{ VLAN_SIG + k }};
{% endfor %}
        interface lo0.{{ VLAN_SIG+k }};
        routing-options {
            autonomous-system {{ VNF_BGP_AS }};
            static {
{% for j in range( NB_VSFO_CP_EXT_NIC ) %}
                route 1.0.0.{{ j+1 }}/32 {
                    next-hop {{ VSFO_ID }}{{ j+1 }}.{{ ((VLAN_SIG + k) / 100)|int }}.{{ ((VLAN_SIG + k) % 100) }}.1;
                    metric 254;
                    bfd-liveness-detection {
                        description "BFD to vrouter primary IP."
                        minimum-interval {{ BFD_DELAY * 1000 }};
                        minimum-receive-interval {{ BFD_TIMEOUT * 1000 }};
                        transmit-interval {
                            minimum-interval {{ BFD_DELAY * 1000 }};
                        }
                        multiplier {{ BFD_RETRIES }};
                        session-mode multihop;
                     }
                }
{% endfor %}
            }
        }
        protocols {
            bgp {
{% for j in range( NB_VSFO_CP_EXT_NIC ) %}
                group sig_vsfo{{ VSFO_ID }}ext{{ j+1 }}vlan{{ VLAN_SIG + k }} {
                    type external;
                    export REDISTRIBUTE_TO_BGP;
                    peer-as {{ CONTRAIL_BGP_AS }};
                    description "Signaling VEPC VPN - {{ VLAN_SIG + k }} - peering session (ext {{ j+1 }})";
                    family inet {
                        unicast;
                    }
                    local-address {{ VSFO_ID }}{{ j+1 }}.{{ ((VLAN_SIG + k) / 100)|int }}.{{ ((VLAN_SIG + k) % 100) }}.3;
                    neighbor {{ VSFO_ID }}{{ j+1 }}.{{ ((VLAN_SIG + k) / 100)|int }}.{{ ((VLAN_SIG + k) % 100) }}.1;
                    neighbor {{ VSFO_ID }}{{ j+1 }}.{{ ((VLAN_SIG + k) / 100)|int }}.{{ ((VLAN_SIG + k) % 100) }}.2;
                }
{% endfor %}
            }
        }
    }
{% endfor %}
{% for k in range( NB_APN_RADIUS + 1 ) %}
    radius_{{ VLAN_RADIUS + k }}_vpn {
        instance-type virtual-router;
        description "Radius VEPC VPN - {{ VLAN_RADIUS + k }}";
{% for j in range( NB_VSFO_CP_EXT_NIC ) %}
        interface ge-0/0/{{ NB_VFAB+1 + j }}.{{ VLAN_RADIUS + k }};
{% endfor %}
        interface lo0.{{ VLAN_RADIUS+k }};
        routing-options {
            autonomous-system {{ VNF_BGP_AS }};
            static {
{% for j in range( NB_VSFO_CP_EXT_NIC ) %}
                route 1.0.0.{{ j+1 }}/32 {
                    next-hop {{ VSFO_ID }}{{ j+1 }}.{{ ((VLAN_RADIUS + k) / 100)|int }}.{{ ((VLAN_RADIUS + k) % 100) }}.1;
                    metric 254;
                    bfd-liveness-detection {
                        description "BFD to vrouter primary IP."
                        minimum-interval {{ BFD_DELAY * 1000 }};
                        minimum-receive-interval {{ BFD_TIMEOUT * 1000 }};
                        transmit-interval {
                            minimum-interval {{ BFD_DELAY * 1000 }};
                        }
                        multiplier {{ BFD_RETRIES }};
                        session-mode multihop;
                     }
                }
{% endfor %}
            }
        }
        protocols {
            bgp {
{% for j in range( NB_VSFO_CP_EXT_NIC ) %}
                group radius_vsfo{{ VSFO_ID }}ext{{ j+1 }}vlan{{ VLAN_RADIUS + k }} {
                    type external;
                    export REDISTRIBUTE_TO_BGP;
                    peer-as {{ CONTRAIL_BGP_AS }};
                    description "Radius VEPC VPN - {{ VLAN_RADIUS + k }} - peering session (ext {{ j+1 }})";
                    family inet {
                        unicast;
                    }
                    local-address {{ VSFO_ID }}{{ j+1 }}.{{ ((VLAN_RADIUS + k) / 100)|int }}.{{ ((VLAN_RADIUS + k) % 100) }}.3;
                    neighbor {{ VSFO_ID }}{{ j+1 }}.{{ ((VLAN_RADIUS + k) / 100)|int }}.{{ ((VLAN_RADIUS + k) % 100) }}.1;
                    neighbor {{ VSFO_ID }}{{ j+1 }}.{{ ((VLAN_RADIUS + k) / 100)|int }}.{{ ((VLAN_RADIUS + k) % 100) }}.2;
                }
{% endfor %}
            }
        }
    }
{% endfor %}
}

protocols {
    bfd {
        traceoptions {
            file bfd-trace;
            flag all;
        }
    }
    ospf {
        area 0.0.0.0 {
            interface ge-0/0/0.0 {
                priority 0;
                hello-interval 1;
                dead-interval 3;
            }
            interface lo0.0 {
                passive;
            }
        }
    }
}

routing-options {
    static {
        route 0.0.0.0/1 next-hop {{ OOB_NET_PREFIX }}.1;
        route 128.0.0.0/1 next-hop {{ OOB_NET_PREFIX }}.1;
    }
    router-id {{ BP_L0_IP_PREFIX }}.{{ VSFO_ID|int }};
    autonomous-system {{ VNF_BGP_AS }};
}
```

```sh
# generate.sh
ansible-playbook vepg_cf_generation.yaml -e "@../out/ansible_param.json"
```