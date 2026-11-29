---
title: INS design overview
description: ''
published: true
date: '2026-11-29T22:52:42.151Z'
tags: []
editor: markdown
dateCreated: '2026-11-29T22:52:42.151Z'
---

::block-drawio
```xml
<mxfile host="embed.diagrams.net">
  <diagram name="Page-1" id="0">
    <mxGraphModel dx="1646" dy="1158" grid="1" gridSize="10" guides="1" tooltips="1" connect="1" arrows="1" fold="1" page="1" pageScale="1" pageWidth="850" pageHeight="1100" math="0" shadow="0">
      <root>
        <mxCell id="0" />
        <mxCell id="1" parent="0" />
        <mxCell id="WkaNkAWPLroQoh_AxZsJ-1" parent="1" style="whiteSpace=wrap;html=1;fillColor=none;dashed=1;" value="" vertex="1">
          <mxGeometry height="380" width="530" x="275" y="350" as="geometry" />
        </mxCell>
        <mxCell id="WkaNkAWPLroQoh_AxZsJ-2" parent="1" style="whiteSpace=wrap;html=1;fillColor=none;dashed=1;" value="" vertex="1">
          <mxGeometry height="300" width="515" x="770" y="50" as="geometry" />
        </mxCell>
        <mxCell id="WkaNkAWPLroQoh_AxZsJ-3" edge="1" parent="1" source="WkaNkAWPLroQoh_AxZsJ-4" style="edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;defaultLabelBackgroundColor=page;" target="WkaNkAWPLroQoh_AxZsJ-10" value="">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
        <mxCell id="WkaNkAWPLroQoh_AxZsJ-4" parent="1" style="rounded=1;whiteSpace=wrap;html=1;roundedPerimeter=1;fillColor=#1ba1e2;fontColor=#ffffff;strokeColor=#006EAF;" value="&lt;div&gt;Sensors&lt;/div&gt;" vertex="1">
          <mxGeometry height="60" width="80" x="505" y="110" as="geometry" />
        </mxCell>
        <mxCell id="WkaNkAWPLroQoh_AxZsJ-5" edge="1" parent="1" source="WkaNkAWPLroQoh_AxZsJ-6" style="edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;defaultLabelBackgroundColor=page;labelPadding=0 4;" target="WkaNkAWPLroQoh_AxZsJ-38" value="">
          <mxGeometry relative="1" x="0.0222" as="geometry">
            <mxPoint x="155" y="290" as="targetPoint" />
          </mxGeometry>
        </mxCell>
        <mxCell id="WkaNkAWPLroQoh_AxZsJ-6" parent="1" style="rounded=1;whiteSpace=wrap;html=1;roundedPerimeter=1;fillColor=#1ba1e2;fontColor=#ffffff;strokeColor=#006EAF;" value="IMU" vertex="1">
          <mxGeometry height="60" width="70" x="90" y="260" as="geometry" />
        </mxCell>
        <mxCell id="WkaNkAWPLroQoh_AxZsJ-7" edge="1" parent="1" source="WkaNkAWPLroQoh_AxZsJ-8" style="edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;defaultLabelBackgroundColor=page;labelPadding=0 4;" target="WkaNkAWPLroQoh_AxZsJ-14" value="">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
        <mxCell id="WkaNkAWPLroQoh_AxZsJ-8" parent="1" style="whiteSpace=wrap;html=1;rounded=1;roundedPerimeter=1;" value="FIFO Buffer" vertex="1">
          <mxGeometry height="60" width="90" x="648" y="260" as="geometry" />
        </mxCell>
        <mxCell id="WkaNkAWPLroQoh_AxZsJ-9" edge="1" parent="1" source="WkaNkAWPLroQoh_AxZsJ-10" style="edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;defaultLabelBackgroundColor=page;labelPadding=0 4;" target="WkaNkAWPLroQoh_AxZsJ-12" value="">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
        <mxCell id="WkaNkAWPLroQoh_AxZsJ-10" parent="1" style="whiteSpace=wrap;html=1;rounded=1;roundedPerimeter=1;" value="Individual FIFO Buffers" vertex="1">
          <mxGeometry height="60" width="120" x="630" y="110" as="geometry" />
        </mxCell>
        <mxCell id="WkaNkAWPLroQoh_AxZsJ-11" edge="1" parent="1" source="WkaNkAWPLroQoh_AxZsJ-12" style="edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;defaultLabelBackgroundColor=page;labelPadding=0 4;" target="WkaNkAWPLroQoh_AxZsJ-40" value="">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
        <mxCell id="WkaNkAWPLroQoh_AxZsJ-12" parent="1" style="whiteSpace=wrap;html=1;rounded=1;roundedPerimeter=1;" value="&lt;div&gt;Measurement&lt;/div&gt;&lt;div&gt;Update&lt;/div&gt;" vertex="1">
          <mxGeometry height="60" width="120" x="795" y="110" as="geometry" />
        </mxCell>
        <mxCell id="WkaNkAWPLroQoh_AxZsJ-13" edge="1" parent="1" source="WkaNkAWPLroQoh_AxZsJ-14" style="edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;defaultLabelBackgroundColor=page;labelPadding=0 4;" target="WkaNkAWPLroQoh_AxZsJ-26" value="">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
        <mxCell id="WkaNkAWPLroQoh_AxZsJ-14" parent="1" style="whiteSpace=wrap;html=1;rounded=1;roundedPerimeter=1;" value="INS Prediction&lt;div&gt;Update&lt;/div&gt;" vertex="1">
          <mxGeometry height="60" width="120" x="795" y="260" as="geometry" />
        </mxCell>
        <mxCell id="WkaNkAWPLroQoh_AxZsJ-15" edge="1" parent="1" source="WkaNkAWPLroQoh_AxZsJ-16" style="edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;defaultLabelBackgroundColor=page;labelPadding=0 4;" target="WkaNkAWPLroQoh_AxZsJ-18" value="">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
        <mxCell id="WkaNkAWPLroQoh_AxZsJ-16" parent="1" style="whiteSpace=wrap;html=1;rounded=1;roundedPerimeter=1;" value="&lt;div&gt;Anti-aliasing&lt;/div&gt;&lt;div&gt;Filter&lt;/div&gt;" vertex="1">
          <mxGeometry height="60" width="100" x="385" y="260" as="geometry" />
        </mxCell>
        <mxCell id="WkaNkAWPLroQoh_AxZsJ-17" edge="1" parent="1" source="WkaNkAWPLroQoh_AxZsJ-18" style="edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;defaultLabelBackgroundColor=page;labelPadding=0 4;" target="WkaNkAWPLroQoh_AxZsJ-8" value="">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
        <mxCell id="WkaNkAWPLroQoh_AxZsJ-18" parent="1" style="whiteSpace=wrap;html=1;rounded=1;roundedPerimeter=1;" value="&lt;div&gt;Downsample&lt;/div&gt;&lt;div&gt;(Accumulate)&lt;/div&gt;" vertex="1">
          <mxGeometry height="60" width="100" x="515" y="260" as="geometry" />
        </mxCell>
        <mxCell id="WkaNkAWPLroQoh_AxZsJ-19" edge="1" parent="1" source="WkaNkAWPLroQoh_AxZsJ-26" style="edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;exitX=1;exitY=0.5;exitDx=0;exitDy=0;defaultLabelBackgroundColor=page;labelPadding=0 4;">
          <mxGeometry relative="1" x="-0.8667" as="geometry">
            <mxPoint x="1305" y="290" as="targetPoint" />
          </mxGeometry>
        </mxCell>
        <mxCell id="WkaNkAWPLroQoh_AxZsJ-20" edge="1" parent="1" source="WkaNkAWPLroQoh_AxZsJ-26" style="edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;exitX=1;exitY=0.5;exitDx=0;exitDy=0;entryX=0.5;entryY=0;entryDx=0;entryDy=0;defaultLabelBackgroundColor=page;labelPadding=0 4;" target="WkaNkAWPLroQoh_AxZsJ-32">
          <mxGeometry relative="1" as="geometry">
            <Array as="points">
              <mxPoint x="1145" y="290" />
              <mxPoint x="1145" y="435" />
            </Array>
          </mxGeometry>
        </mxCell>
        <mxCell id="WkaNkAWPLroQoh_AxZsJ-21" edge="1" parent="1" source="WkaNkAWPLroQoh_AxZsJ-26" style="edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;exitX=0.25;exitY=0;exitDx=0;exitDy=0;defaultLabelBackgroundColor=page;labelPadding=0 4;" target="WkaNkAWPLroQoh_AxZsJ-12">
          <mxGeometry relative="1" x="-0.3021" as="geometry">
            <Array as="points">
              <mxPoint x="995" y="260" />
              <mxPoint x="995" y="210" />
              <mxPoint x="855" y="210" />
            </Array>
          </mxGeometry>
        </mxCell>
        <mxCell id="WkaNkAWPLroQoh_AxZsJ-22" edge="1" parent="1" source="WkaNkAWPLroQoh_AxZsJ-26" style="edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;exitX=1;exitY=0.5;exitDx=0;exitDy=0;entryX=0.5;entryY=0;entryDx=0;entryDy=0;defaultLabelBackgroundColor=page;labelPadding=0 4;" target="WkaNkAWPLroQoh_AxZsJ-14">
          <mxGeometry relative="1" x="0.3514" as="geometry">
            <Array as="points">
              <mxPoint x="995" y="290" />
              <mxPoint x="995" y="210" />
              <mxPoint x="855" y="210" />
            </Array>
          </mxGeometry>
        </mxCell>
        <mxCell id="WkaNkAWPLroQoh_AxZsJ-23" connectable="0" parent="WkaNkAWPLroQoh_AxZsJ-22" style="edgeLabel;html=1;align=center;verticalAlign=middle;resizable=0;points=[];inheritText=1;defaultLabelBackgroundColor=page;labelPadding=0 4;" value="&lt;div&gt;&lt;font style=&quot;font-size: 15px;&quot;&gt;&amp;nbsp;&lt;/font&gt;&lt;/div&gt;&lt;div&gt;&lt;font style=&quot;font-size: 15px;&quot;&gt;$$\hat{x}_d, P_d$$&lt;/font&gt;&lt;/div&gt;" vertex="1">
          <mxGeometry relative="1" x="0.5081" y="1" as="geometry">
            <mxPoint x="29" y="-21" as="offset" />
          </mxGeometry>
        </mxCell>
        <mxCell id="WkaNkAWPLroQoh_AxZsJ-24" connectable="0" parent="WkaNkAWPLroQoh_AxZsJ-22" style="edgeLabel;html=1;align=center;verticalAlign=middle;resizable=0;points=[];inheritText=1;defaultLabelBackgroundColor=page;labelPadding=0 4;" value="&lt;div&gt;&lt;font style=&quot;font-size: 15px;&quot;&gt;&amp;nbsp;&lt;/font&gt;&lt;/div&gt;&lt;div&gt;&lt;font style=&quot;font-size: 15px;&quot;&gt;$$\hat{x}_d$$&lt;/font&gt;&lt;/div&gt;" vertex="1">
          <mxGeometry relative="1" x="0.5081" y="1" as="geometry">
            <mxPoint x="419" y="64" as="offset" />
          </mxGeometry>
        </mxCell>
        <mxCell id="WkaNkAWPLroQoh_AxZsJ-25" connectable="0" parent="WkaNkAWPLroQoh_AxZsJ-22" style="edgeLabel;html=1;align=center;verticalAlign=middle;resizable=0;points=[];inheritText=1;defaultLabelBackgroundColor=page;labelPadding=0 4;" value="&lt;div&gt;&lt;font style=&quot;font-size: 15px;&quot;&gt;&amp;nbsp;&lt;/font&gt;&lt;/div&gt;&lt;div&gt;&lt;font style=&quot;font-size: 15px;&quot;&gt;$$\hat{x}$$&lt;/font&gt;&lt;/div&gt;" vertex="1">
          <mxGeometry relative="1" x="0.5081" y="1" as="geometry">
            <mxPoint x="-51" y="469" as="offset" />
          </mxGeometry>
        </mxCell>
        <mxCell id="WkaNkAWPLroQoh_AxZsJ-26" parent="1" style="whiteSpace=wrap;html=1;rounded=1;roundedPerimeter=1;" value="&lt;div&gt;Delayed Nominal State&lt;/div&gt;&lt;div&gt;and Covariance&lt;/div&gt;" vertex="1">
          <mxGeometry height="60" width="140" x="955" y="260" as="geometry" />
        </mxCell>
        <mxCell id="WkaNkAWPLroQoh_AxZsJ-27" edge="1" parent="1" source="WkaNkAWPLroQoh_AxZsJ-32" style="edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;exitX=0.201;exitY=0.966;exitDx=0;exitDy=0;defaultLabelBackgroundColor=page;labelPadding=0 4;entryX=1;entryY=0.5;entryDx=0;entryDy=0;exitPerimeter=0;" target="WkaNkAWPLroQoh_AxZsJ-34">
          <mxGeometry relative="1" x="-0.3697" as="geometry">
            <Array as="points">
              <mxPoint x="972.9000000000001" y="405.1" />
            </Array>
            <mxPoint x="530" y="440" as="targetPoint" />
          </mxGeometry>
        </mxCell>
        <mxCell id="WkaNkAWPLroQoh_AxZsJ-28" connectable="0" parent="WkaNkAWPLroQoh_AxZsJ-27" style="edgeLabel;html=1;align=center;verticalAlign=middle;resizable=0;points=[];inheritText=1;defaultLabelBackgroundColor=page;labelPadding=0 4;" value="Biases&amp;nbsp;" vertex="1">
          <mxGeometry relative="1" x="-0.8155" as="geometry">
            <mxPoint x="-25" as="offset" />
          </mxGeometry>
        </mxCell>
        <mxCell id="WkaNkAWPLroQoh_AxZsJ-29" connectable="0" parent="WkaNkAWPLroQoh_AxZsJ-27" style="edgeLabel;html=1;align=center;verticalAlign=middle;resizable=0;points=[];inheritText=1;defaultLabelBackgroundColor=page;labelPadding=0 4;" value="Biases" vertex="1">
          <mxGeometry relative="1" x="0.4954" y="1" as="geometry">
            <mxPoint x="-78" y="-1" as="offset" />
          </mxGeometry>
        </mxCell>
        <mxCell id="WkaNkAWPLroQoh_AxZsJ-30" edge="1" parent="1" source="WkaNkAWPLroQoh_AxZsJ-32" style="edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;exitX=0.844;exitY=0.892;exitDx=0;exitDy=0;defaultLabelBackgroundColor=page;labelPadding=0 4;entryX=1;entryY=0.5;entryDx=0;entryDy=0;exitPerimeter=0;" target="WkaNkAWPLroQoh_AxZsJ-59">
          <mxGeometry relative="1" x="0.13" as="geometry">
            <mxPoint x="960" y="445" as="sourcePoint" />
            <mxPoint x="815" y="495" as="targetPoint" />
          </mxGeometry>
        </mxCell>
        <mxCell id="WkaNkAWPLroQoh_AxZsJ-31" connectable="0" parent="WkaNkAWPLroQoh_AxZsJ-30" style="edgeLabel;html=1;align=center;verticalAlign=middle;resizable=0;points=[];inheritText=1;defaultLabelBackgroundColor=page;labelPadding=0 4;" value="Kinematic States" vertex="1">
          <mxGeometry relative="1" x="0.24" as="geometry">
            <mxPoint x="64" as="offset" />
          </mxGeometry>
        </mxCell>
        <mxCell id="WkaNkAWPLroQoh_AxZsJ-32" parent="1" style="shape=trapezoid;perimeter=trapezoidPerimeter;whiteSpace=wrap;html=1;shapeInside=1;fixedSize=1;rotation=90;" value="Demux" vertex="1">
          <mxGeometry height="20" width="100" x="935" y="425" as="geometry" />
        </mxCell>
        <mxCell id="WkaNkAWPLroQoh_AxZsJ-33" connectable="0" parent="1" style="group" value="" vertex="1">
          <mxGeometry height="40" width="40" x="330" y="400" as="geometry" />
        </mxCell>
        <mxCell id="WkaNkAWPLroQoh_AxZsJ-34" parent="WkaNkAWPLroQoh_AxZsJ-33" style="ellipse;whiteSpace=wrap;html=1;shapeInside=1;aspect=fixed;" value="" vertex="1">
          <mxGeometry height="40" width="40" y="-15" as="geometry" />
        </mxCell>
        <mxCell id="WkaNkAWPLroQoh_AxZsJ-35" parent="WkaNkAWPLroQoh_AxZsJ-33" style="text;html=1;whiteSpace=wrap;strokeColor=none;fillColor=none;align=center;verticalAlign=middle;rounded=0;" value="&lt;font style=&quot;font-size: 20px;&quot;&gt;-&lt;/font&gt;" vertex="1">
          <mxGeometry height="10" width="10" x="25" as="geometry" />
        </mxCell>
        <mxCell id="WkaNkAWPLroQoh_AxZsJ-36" edge="1" parent="1" source="WkaNkAWPLroQoh_AxZsJ-38" style="edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;exitX=1;exitY=0.5;exitDx=0;exitDy=0;entryX=0;entryY=0.5;entryDx=0;entryDy=0;defaultLabelBackgroundColor=page;labelPadding=0 4;" target="WkaNkAWPLroQoh_AxZsJ-16">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
        <mxCell id="WkaNkAWPLroQoh_AxZsJ-37" edge="1" parent="1" source="WkaNkAWPLroQoh_AxZsJ-38" style="edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;exitX=1;exitY=0.5;exitDx=0;exitDy=0;entryX=0.5;entryY=0;entryDx=0;entryDy=0;defaultLabelBackgroundColor=page;labelPadding=0 4;" target="WkaNkAWPLroQoh_AxZsJ-34">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
        <mxCell id="WkaNkAWPLroQoh_AxZsJ-38" parent="1" style="rounded=1;whiteSpace=wrap;html=1;roundedPerimeter=1;" value="&lt;div&gt;Dyanamic&lt;/div&gt;&lt;div&gt;Notch Filter&lt;/div&gt;" vertex="1">
          <mxGeometry height="60" width="110" x="205" y="260" as="geometry" />
        </mxCell>
        <mxCell id="WkaNkAWPLroQoh_AxZsJ-39" edge="1" parent="1" style="edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;exitX=0.661;exitY=0.998;exitDx=0;exitDy=0;entryX=0.705;entryY=0.022;entryDx=0;entryDy=0;defaultLabelBackgroundColor=page;labelPadding=0 4;">
          <mxGeometry relative="1" x="-0.0066" as="geometry">
            <mxPoint x="1044.6875903614457" y="170" as="sourcePoint" />
            <mxPoint x="1045.310920502092" y="260" as="targetPoint" />
          </mxGeometry>
        </mxCell>
        <mxCell id="WkaNkAWPLroQoh_AxZsJ-40" parent="1" style="whiteSpace=wrap;html=1;rounded=1;roundedPerimeter=1;" value="Error State Injection and Reset" vertex="1">
          <mxGeometry height="60" width="120" x="970" y="110" as="geometry" />
        </mxCell>
        <mxCell id="WkaNkAWPLroQoh_AxZsJ-41" parent="1" style="text;html=1;whiteSpace=wrap;strokeColor=none;fillColor=none;align=center;verticalAlign=middle;rounded=0;" value="&lt;font style=&quot;font-size: 15px;&quot;&gt;&lt;b&gt;Error State Kalman &lt;font&gt;Filter &lt;/font&gt;(ESKF)&lt;/b&gt;&lt;/font&gt;" vertex="1">
          <mxGeometry height="30" width="245" x="770" y="50" as="geometry" />
        </mxCell>
        <mxCell id="WkaNkAWPLroQoh_AxZsJ-42" connectable="0" parent="1" style="group" value="" vertex="1">
          <mxGeometry height="40" width="40" x="330" y="450" as="geometry" />
        </mxCell>
        <mxCell id="WkaNkAWPLroQoh_AxZsJ-43" parent="WkaNkAWPLroQoh_AxZsJ-42" style="ellipse;whiteSpace=wrap;html=1;shapeInside=1;aspect=fixed;" value="" vertex="1">
          <mxGeometry height="40" width="40" as="geometry" />
        </mxCell>
        <mxCell id="WkaNkAWPLroQoh_AxZsJ-44" parent="WkaNkAWPLroQoh_AxZsJ-42" style="text;html=1;whiteSpace=wrap;strokeColor=none;fillColor=none;align=center;verticalAlign=middle;rounded=0;" value="&lt;font style=&quot;font-size: 20px;&quot;&gt;+&lt;/font&gt;" vertex="1">
          <mxGeometry height="10" width="10" x="15" y="5" as="geometry" />
        </mxCell>
        <mxCell id="WkaNkAWPLroQoh_AxZsJ-45" parent="WkaNkAWPLroQoh_AxZsJ-42" style="text;html=1;whiteSpace=wrap;strokeColor=none;fillColor=none;align=center;verticalAlign=middle;rounded=0;" value="&lt;font style=&quot;font-size: 20px;&quot;&gt;-&lt;/font&gt;" vertex="1">
          <mxGeometry height="10" width="10" x="25" y="15" as="geometry" />
        </mxCell>
        <mxCell id="WkaNkAWPLroQoh_AxZsJ-46" edge="1" parent="1" source="WkaNkAWPLroQoh_AxZsJ-34" style="edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;exitX=0.5;exitY=1;exitDx=0;exitDy=0;defaultLabelBackgroundColor=page;labelPadding=0 4;entryX=0.5;entryY=0;entryDx=0;entryDy=0;" target="WkaNkAWPLroQoh_AxZsJ-43">
          <mxGeometry relative="1" as="geometry">
            <mxPoint x="350.1111111111111" y="490" as="targetPoint" />
          </mxGeometry>
        </mxCell>
        <mxCell id="WkaNkAWPLroQoh_AxZsJ-47" parent="1" style="text;html=1;whiteSpace=wrap;strokeColor=none;fillColor=none;align=center;verticalAlign=middle;rounded=0;" value="Delayed ESKF INS Prediction" vertex="1">
          <mxGeometry height="30" width="200" x="1095" y="260" as="geometry" />
        </mxCell>
        <mxCell id="WkaNkAWPLroQoh_AxZsJ-48" parent="1" style="text;html=1;whiteSpace=wrap;strokeColor=none;fillColor=none;align=center;verticalAlign=middle;rounded=0;" value="&lt;font style=&quot;font-size: 20px;&quot;&gt;+&lt;/font&gt;" vertex="1">
          <mxGeometry height="10" width="10" x="345" y="390" as="geometry" />
        </mxCell>
        <mxCell id="WkaNkAWPLroQoh_AxZsJ-49" edge="1" parent="1" source="WkaNkAWPLroQoh_AxZsJ-52" style="edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;defaultLabelBackgroundColor=page;labelPadding=0 4;" target="WkaNkAWPLroQoh_AxZsJ-56" value="">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
        <mxCell id="WkaNkAWPLroQoh_AxZsJ-50" edge="1" parent="1" source="WkaNkAWPLroQoh_AxZsJ-52" style="edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;exitX=1;exitY=0.5;exitDx=0;exitDy=0;defaultLabelBackgroundColor=page;labelPadding=0 4;">
          <mxGeometry relative="1" x="0.0609" as="geometry">
            <Array as="points">
              <mxPoint x="515" y="590" />
              <mxPoint x="515" y="690" />
            </Array>
            <mxPoint x="835" y="690" as="targetPoint" />
          </mxGeometry>
        </mxCell>
        <mxCell id="WkaNkAWPLroQoh_AxZsJ-51" connectable="0" parent="WkaNkAWPLroQoh_AxZsJ-50" style="edgeLabel;html=1;align=center;verticalAlign=middle;resizable=0;points=[];inheritText=1;defaultLabelBackgroundColor=page;labelPadding=0 4;" value="Current INS Estimate" vertex="1">
          <mxGeometry relative="1" x="0.6348" y="-1" as="geometry">
            <mxPoint x="-113" y="-1" as="offset" />
          </mxGeometry>
        </mxCell>
        <mxCell id="WkaNkAWPLroQoh_AxZsJ-52" parent="1" style="whiteSpace=wrap;html=1;rounded=1;roundedPerimeter=1;" value="INS Output Prediction" vertex="1">
          <mxGeometry height="60" width="90" x="385" y="560" as="geometry" />
        </mxCell>
        <mxCell id="WkaNkAWPLroQoh_AxZsJ-53" edge="1" parent="1" source="WkaNkAWPLroQoh_AxZsJ-43" style="edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;exitX=0.5;exitY=1;exitDx=0;exitDy=0;defaultLabelBackgroundColor=page;labelPadding=0 4;entryX=0;entryY=0.5;entryDx=0;entryDy=0;" target="WkaNkAWPLroQoh_AxZsJ-52">
          <mxGeometry relative="1" x="-0.6982" as="geometry">
            <mxPoint x="350.1111111111111" y="510" as="targetPoint" />
          </mxGeometry>
        </mxCell>
        <mxCell id="WkaNkAWPLroQoh_AxZsJ-54" edge="1" parent="1" source="WkaNkAWPLroQoh_AxZsJ-56" style="edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;defaultLabelBackgroundColor=page;labelPadding=0 4;entryX=0.5;entryY=1;entryDx=0;entryDy=0;" target="WkaNkAWPLroQoh_AxZsJ-59">
          <mxGeometry relative="1" x="-0.425" as="geometry">
            <mxPoint x="995" y="500" as="targetPoint" />
          </mxGeometry>
        </mxCell>
        <mxCell id="WkaNkAWPLroQoh_AxZsJ-55" connectable="0" parent="WkaNkAWPLroQoh_AxZsJ-54" style="edgeLabel;html=1;align=center;verticalAlign=middle;resizable=0;points=[];inheritText=1;defaultLabelBackgroundColor=page;labelPadding=0 4;" value="Delayed Output Prediction" vertex="1">
          <mxGeometry relative="1" x="0.3685" y="-1" as="geometry">
            <mxPoint as="offset" />
          </mxGeometry>
        </mxCell>
        <mxCell id="WkaNkAWPLroQoh_AxZsJ-56" parent="1" style="whiteSpace=wrap;html=1;rounded=1;roundedPerimeter=1;" value="FIFO Buffer" vertex="1">
          <mxGeometry height="60" width="120" x="545" y="560" as="geometry" />
        </mxCell>
        <mxCell id="WkaNkAWPLroQoh_AxZsJ-57" connectable="0" parent="1" style="group" value="" vertex="1">
          <mxGeometry height="40" width="40" x="698" y="450" as="geometry" />
        </mxCell>
        <mxCell id="WkaNkAWPLroQoh_AxZsJ-58" connectable="0" parent="WkaNkAWPLroQoh_AxZsJ-57" style="group" value="" vertex="1">
          <mxGeometry height="40" width="40" as="geometry" />
        </mxCell>
        <mxCell id="WkaNkAWPLroQoh_AxZsJ-59" parent="WkaNkAWPLroQoh_AxZsJ-58" style="ellipse;whiteSpace=wrap;html=1;shapeInside=1;aspect=fixed;" value="" vertex="1">
          <mxGeometry height="40" width="40" as="geometry" />
        </mxCell>
        <mxCell id="WkaNkAWPLroQoh_AxZsJ-60" parent="WkaNkAWPLroQoh_AxZsJ-58" style="text;html=1;whiteSpace=wrap;strokeColor=none;fillColor=none;align=center;verticalAlign=middle;rounded=0;" value="&lt;font style=&quot;font-size: 20px;&quot;&gt;+&lt;/font&gt;" vertex="1">
          <mxGeometry height="10" width="10" x="25" y="15" as="geometry" />
        </mxCell>
        <mxCell id="WkaNkAWPLroQoh_AxZsJ-61" parent="WkaNkAWPLroQoh_AxZsJ-58" style="text;html=1;whiteSpace=wrap;strokeColor=none;fillColor=none;align=center;verticalAlign=middle;rounded=0;" value="&lt;font style=&quot;font-size: 20px;&quot;&gt;-&lt;/font&gt;" vertex="1">
          <mxGeometry height="10" width="10" x="15" y="25" as="geometry" />
        </mxCell>
        <mxCell id="WkaNkAWPLroQoh_AxZsJ-62" edge="1" parent="1" source="WkaNkAWPLroQoh_AxZsJ-59" style="edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;defaultLabelBackgroundColor=page;labelPadding=0 4;entryX=1;entryY=0.5;entryDx=0;entryDy=0;" target="WkaNkAWPLroQoh_AxZsJ-67" value="">
          <mxGeometry relative="1" as="geometry">
            <mxPoint x="965" y="470" as="targetPoint" />
          </mxGeometry>
        </mxCell>
        <mxCell id="WkaNkAWPLroQoh_AxZsJ-63" edge="1" parent="1" source="WkaNkAWPLroQoh_AxZsJ-67" style="edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;entryX=1;entryY=0.5;entryDx=0;entryDy=0;defaultLabelBackgroundColor=page;labelPadding=0 4;" target="WkaNkAWPLroQoh_AxZsJ-43">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
        <mxCell id="WkaNkAWPLroQoh_AxZsJ-64" connectable="0" parent="WkaNkAWPLroQoh_AxZsJ-63" style="edgeLabel;html=1;align=center;verticalAlign=middle;resizable=0;points=[];inheritText=1;defaultLabelBackgroundColor=page;labelPadding=0 4;" value="IMU Correction" vertex="1">
          <mxGeometry relative="1" x="-0.2266" as="geometry">
            <mxPoint x="-32" as="offset" />
          </mxGeometry>
        </mxCell>
        <mxCell id="WkaNkAWPLroQoh_AxZsJ-65" edge="1" parent="1" source="WkaNkAWPLroQoh_AxZsJ-67" style="edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;defaultLabelBackgroundColor=page;labelPadding=0 4;" target="WkaNkAWPLroQoh_AxZsJ-56" value="">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
        <mxCell id="WkaNkAWPLroQoh_AxZsJ-66" connectable="0" parent="WkaNkAWPLroQoh_AxZsJ-65" style="edgeLabel;html=1;align=center;verticalAlign=middle;resizable=0;points=[];inheritText=1;defaultLabelBackgroundColor=page;labelPadding=0 4;" value="Buffer Correction" vertex="1">
          <mxGeometry relative="1" x="-0.359" y="-2" as="geometry">
            <mxPoint as="offset" />
          </mxGeometry>
        </mxCell>
        <mxCell id="WkaNkAWPLroQoh_AxZsJ-67" parent="1" style="whiteSpace=wrap;html=1;rounded=1;roundedPerimeter=1;" value="Corrector Algorithm" vertex="1">
          <mxGeometry height="60" width="120" x="545" y="440" as="geometry" />
        </mxCell>
        <mxCell id="WkaNkAWPLroQoh_AxZsJ-68" parent="1" style="text;html=1;whiteSpace=wrap;strokeColor=none;fillColor=none;align=center;verticalAlign=middle;rounded=0;" value="Delay by 100ms" vertex="1">
          <mxGeometry height="30" width="120" x="633" y="230" as="geometry" />
        </mxCell>
        <mxCell id="WkaNkAWPLroQoh_AxZsJ-69" parent="1" style="text;html=1;whiteSpace=wrap;strokeColor=none;fillColor=none;align=center;verticalAlign=middle;rounded=0;" value="Delay by 100ms" vertex="1">
          <mxGeometry height="30" width="120" x="630" y="80" as="geometry" />
        </mxCell>
        <mxCell id="WkaNkAWPLroQoh_AxZsJ-70" parent="1" style="text;html=1;whiteSpace=wrap;strokeColor=none;fillColor=none;align=center;verticalAlign=middle;rounded=0;" value="Delay by 100ms" vertex="1">
          <mxGeometry height="30" width="120" x="545" y="620" as="geometry" />
        </mxCell>
        <mxCell id="WkaNkAWPLroQoh_AxZsJ-71" parent="1" style="text;html=1;whiteSpace=wrap;strokeColor=none;fillColor=none;align=center;verticalAlign=middle;rounded=0;" value="&lt;b&gt;&lt;font style=&quot;font-size: 15px;&quot;&gt;Fast Output Predictor&lt;/font&gt;&lt;/b&gt;" vertex="1">
          <mxGeometry height="30" width="190" x="275" y="700" as="geometry" />
        </mxCell>
      </root>
    </mxGraphModel>
  </diagram>
</mxfile>

```
::

