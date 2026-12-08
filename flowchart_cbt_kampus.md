<mxfile host="app.diagrams.net" agent="Gemini">
  <diagram id="cbt_flowchart" name="Flowchart Bisnis CBT Kampus">
    <mxGraphModel dx="1419" dy="841" grid="1" gridSize="10" guides="1" tooltips="1" connect="1" arrows="1" fold="1" page="1" pageScale="1" pageWidth="1200" pageHeight="1400" math="0" shadow="0">
      <root>
        <mxCell id="0" />
        <mxCell id="1" parent="0" />
        <mxCell id="lane_admin" parent="1" style="swimlane;whiteSpace=wrap;html=1;fillColor=#FFFFFF;strokeColor=light-dark(#000000, #5c79a3);" value="Admin" vertex="1">
          <mxGeometry height="1300" width="220" x="40" y="40" as="geometry" />
        </mxCell>
        <mxCell id="node_admin_manage" parent="lane_admin" style="rounded=0;whiteSpace=wrap;html=1;fillColor=#FFFFFF;strokeColor=light-dark(#000000, #5c79a3);" value="Kelola Data Master&#xa;(users, mahasiswa, matkul)" vertex="1">
          <mxGeometry height="60" width="180" x="20" y="420" as="geometry" />
        </mxCell>
        <mxCell id="node_admin_report" parent="lane_admin" style="rounded=0;whiteSpace=wrap;html=1;fillColor=#FFFFFF;strokeColor=#000000;" value="Lihat Hasil &amp; Rekap Nilai Ujian&#xa;(tabel hasil)" vertex="1">
          <mxGeometry height="60" width="180" x="10" y="1200" as="geometry" />
        </mxCell>
        <mxCell id="lane_petugas" parent="1" style="swimlane;whiteSpace=wrap;html=1;fillColor=#FFFFFF;strokeColor=#000000;" value="Petugas / Dosen" vertex="1">
          <mxGeometry height="1300" width="220" x="260" y="40" as="geometry" />
        </mxCell>
        <mxCell id="node_petugas_soal" parent="lane_petugas" style="rounded=0;whiteSpace=wrap;html=1;fillColor=light-dark(#FFFFFF,#121212);strokeColor=#000000;" value="Buat Bank Soal &amp; Input Soal&#xa;(tabel ujian &amp; soal)" vertex="1">
          <mxGeometry height="60" width="180" x="20" y="420" as="geometry" />
        </mxCell>
        <mxCell id="node_petugas_aktif" parent="lane_petugas" style="rounded=0;whiteSpace=wrap;html=1;fillColor=light-dark(#FFFFFF,#121212);strokeColor=light-dark(#000000, #446e2c);" value="Atur Jadwal &amp; Status Ujian&#xa;(status = aktif)" vertex="1">
          <mxGeometry height="60" width="180" x="20" y="500" as="geometry" />
        </mxCell>
        <mxCell id="node_petugas_report" parent="lane_petugas" style="rounded=0;whiteSpace=wrap;html=1;fillColor=#FFFFFF;strokeColor=#000000;" value="Lihat Hasil &amp; Rekap Nilai Ujian&#xa;(tabel hasil &amp; peserta_ujian)" vertex="1">
          <mxGeometry height="60" width="180" x="10" y="1205" as="geometry" />
        </mxCell>
        <mxCell id="lane_sistem" parent="1" style="swimlane;whiteSpace=wrap;html=1;fillColor=#FFFFFF;strokeColor=#000000;" value="Sistem" vertex="1">
          <mxGeometry height="1300" width="280" x="480" y="40" as="geometry" />
        </mxCell>
        <mxCell id="node_start" parent="lane_sistem" style="ellipse;whiteSpace=wrap;html=1;fillColor=#FFFFFF;strokeColor=#000000;" value="Mulai" vertex="1">
          <mxGeometry height="50" width="100" x="90" y="40" as="geometry" />
        </mxCell>
        <mxCell id="node_login" parent="lane_sistem" style="shape=parallelogram;perimeter=parallelogramPerimeter;whiteSpace=wrap;html=1;fixedSize=1;fillColor=#FFFFFF;strokeColor=light-dark(#000000, #d7817e);" value="Tampil Halaman Login&#xa;(Input Username &amp; Password)" vertex="1">
          <mxGeometry height="60" width="180" x="50" y="120" as="geometry" />
        </mxCell>
        <mxCell id="node_check_account" parent="lane_sistem" style="rhombus;whiteSpace=wrap;html=1;fillColor=#FFFFFF;strokeColor=#000000;" value="Akun Valid?&#xa;(tabel users)" vertex="1">
          <mxGeometry height="80" width="120" x="80" y="210" as="geometry" />
        </mxCell>
        <mxCell id="node_check_role" parent="lane_sistem" style="rounded=0;whiteSpace=wrap;html=1;fillColor=#FFFFFF;strokeColor=#000000;" value="Cek Role Pengguna&#xa;(admin / petugas / mahasiswa)" vertex="1">
          <mxGeometry height="60" width="160" x="60" y="320" as="geometry" />
        </mxCell>
        <mxCell id="node_token_invalid" parent="lane_sistem" style="shape=parallelogram;perimeter=parallelogramPerimeter;whiteSpace=wrap;html=1;fillColor=#FFFFFF;strokeColor=#000000;" value="Pesan Token / Waktu Tidak Valid" vertex="1">
          <mxGeometry height="50" width="130" x="80" y="425" as="geometry" />
        </mxCell>
        <mxCell id="node_check_token" parent="lane_sistem" style="rhombus;whiteSpace=wrap;html=1;fillColor=#FFFFFF;strokeColor=#000000;" value="Token &amp; Waktu Valid?" vertex="1">
          <mxGeometry height="80" width="120" x="80" y="540" as="geometry" />
        </mxCell>
        <mxCell id="node_start_session" parent="lane_sistem" style="rounded=0;whiteSpace=wrap;html=1;fillColor=#FFFFFF;strokeColor=#000000;" value="Buat Sesi Ujian, Tampil Soal&#xa;&amp; Jalankan Timer (peserta_ujian)" vertex="1">
          <mxGeometry height="60" width="180" x="50" y="660" as="geometry" />
        </mxCell>
        <mxCell id="node_save_answer" parent="lane_sistem" style="rounded=0;whiteSpace=wrap;html=1;fillColor=#FFFFFF;strokeColor=#000000;" value="Simpan Jawaban&#xa;(tabel jawaban)" vertex="1">
          <mxGeometry height="60" width="180" x="50" y="750" as="geometry" />
        </mxCell>
        <mxCell id="node_grade_auto" parent="lane_sistem" style="rounded=0;whiteSpace=wrap;html=1;fillColor=#FFFFFF;strokeColor=#000000;" value="Kunci Sesi, Hitung Skor PG Otomatis&#xa;&amp; Simpan ke Tabel Hasil" vertex="1">
          <mxGeometry height="60" width="180" x="50" y="930" as="geometry" />
        </mxCell>
        <mxCell id="node_end" parent="lane_sistem" style="ellipse;whiteSpace=wrap;html=1;fillColor=#FFFFFF;strokeColor=#000000;" value="Selesai" vertex="1">
          <mxGeometry height="50" width="100" x="90" y="1210" as="geometry" />
        </mxCell>
        <mxCell id="lane_mhs" parent="1" style="swimlane;whiteSpace=wrap;html=1;fillColor=#FFFFFF;strokeColor=#000000;" value="Mahasiswa" vertex="1">
          <mxGeometry height="1300" width="240" x="760" y="40" as="geometry" />
        </mxCell>
        <mxCell id="node_mhs_select" parent="lane_mhs" style="shape=parallelogram;perimeter=parallelogramPerimeter;whiteSpace=wrap;html=1;fixedSize=1;fillColor=#FFFFFF;strokeColor=#000000;" value="Pilih Ujian Aktif &amp; Input Token&#xa;(tabel ujian)" vertex="1">
          <mxGeometry height="60" width="200" x="20" y="420" as="geometry" />
        </mxCell>
        <mxCell id="node_mhs_do_exam" parent="lane_mhs" style="rounded=0;whiteSpace=wrap;html=1;fillColor=#FFFFFF;strokeColor=#000000;" value="Kerjakan Soal Ujian" vertex="1">
          <mxGeometry height="60" width="180" x="30" y="660" as="geometry" />
        </mxCell>
        <mxCell id="N5uKEmIVF3VJ57IYkMZJ-1" edge="1" parent="lane_mhs" source="node_check_finish" style="edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;exitX=0.5;exitY=0;exitDx=0;exitDy=0;entryX=0.5;entryY=1;entryDx=0;entryDy=0;defaultLabelBackgroundColor=page;labelPadding=0 4;" target="node_mhs_do_exam">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
        <mxCell id="node_check_finish" parent="lane_mhs" style="rhombus;whiteSpace=wrap;html=1;fillColor=#FFFFFF;strokeColor=#9673a6;" value="Klik Selesai / Waktu Habis?" vertex="1">
          <mxGeometry height="80" width="120" x="60" y="820" as="geometry" />
        </mxCell>
        <mxCell id="node_mhs_view_result" parent="lane_mhs" style="shape=parallelogram;perimeter=parallelogramPerimeter;whiteSpace=wrap;html=1;fixedSize=1;fillColor=#FFFFFF;strokeColor=#000000;" value="Lihat Hasil / Nilai Akhir&#xa;(tabel hasil)" vertex="1">
          <mxGeometry height="60" width="160" x="40" y="1205" as="geometry" />
        </mxCell>
        <mxCell id="e1" edge="1" parent="1" source="node_start" target="node_login">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
        <mxCell id="e2" edge="1" parent="1" source="node_login" target="node_check_account">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
        <mxCell id="e5" edge="1" parent="1" source="node_check_account" target="node_check_role">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
        <mxCell id="e_role_admin" edge="1" parent="1" source="node_check_role" target="node_admin_manage">
          <mxGeometry relative="1" as="geometry">
            <Array as="points">
              <mxPoint x="570" y="370" />
              <mxPoint x="150" y="370" />
            </Array>
          </mxGeometry>
        </mxCell>
        <mxCell id="e_role_petugas" edge="1" parent="1" source="node_check_role" target="node_petugas_soal">
          <mxGeometry relative="1" as="geometry">
            <Array as="points">
              <mxPoint x="570" y="370" />
              <mxPoint x="370" y="370" />
            </Array>
          </mxGeometry>
        </mxCell>
        <mxCell id="e_admin_end" edge="1" parent="1" source="node_admin_manage" target="node_admin_report">
          <mxGeometry relative="1" as="geometry">
            <Array as="points">
              <mxPoint x="150" y="930" />
            </Array>
          </mxGeometry>
        </mxCell>
        <mxCell id="e_admin_to_end" edge="1" parent="1" source="node_admin_report" target="node_end">
          <mxGeometry relative="1" x="-0.1349" as="geometry">
            <Array as="points">
              <mxPoint x="120" y="1320" />
              <mxPoint x="230" y="1320" />
              <mxPoint x="510" y="1320" />
            </Array>
          </mxGeometry>
        </mxCell>
        <mxCell id="e_petugas_1" edge="1" parent="1" source="node_petugas_soal" target="node_petugas_aktif">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
        <mxCell id="e_petugas_2" edge="1" parent="1" source="node_petugas_aktif" target="node_petugas_report">
          <mxGeometry relative="1" as="geometry">
            <Array as="points">
              <mxPoint x="370" y="930" />
            </Array>
          </mxGeometry>
        </mxCell>
        <mxCell id="e_mhs_1" edge="1" parent="1" source="node_mhs_select" target="node_check_token">
          <mxGeometry relative="1" as="geometry">
            <Array as="points">
              <mxPoint x="870" y="580" />
            </Array>
          </mxGeometry>
        </mxCell>
        <mxCell id="e_token_fail" edge="1" parent="1" source="node_check_token" target="node_token_invalid">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
        <mxCell id="e_token_valid" edge="1" parent="1" source="node_check_token" target="node_start_session">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
        <mxCell id="e_answer_check" edge="1" parent="1" source="node_save_answer" style="exitX=0.389;exitY=0.833;exitDx=0;exitDy=0;exitPerimeter=0;" target="node_check_finish">
          <mxGeometry relative="1" x="0.0761" as="geometry">
            <Array as="points">
              <mxPoint x="600.02" y="890" />
            </Array>
          </mxGeometry>
        </mxCell>
        <mxCell id="e_exam_finish" edge="1" parent="1" source="node_check_finish" style="entryX=0.438;entryY=0.025;entryDx=0;entryDy=0;entryPerimeter=0;" target="node_grade_auto">
          <mxGeometry relative="1" x="-0.002" as="geometry">
            <Array as="points">
              <mxPoint x="720" y="920" />
              <mxPoint x="610" y="920" />
            </Array>
          </mxGeometry>
        </mxCell>
        <mxCell id="e_grade_view" edge="1" parent="1" style="entryX=0.5;entryY=0;entryDx=0;entryDy=0;" target="node_mhs_view_result">
          <mxGeometry relative="1" x="0.0024" as="geometry">
            <Array as="points">
              <mxPoint x="880" y="1010" />
            </Array>
            <mxPoint x="715" y="1010.0000000000002" as="sourcePoint" />
            <mxPoint x="883.8679245283022" y="1245.0000000000002" as="targetPoint" />
          </mxGeometry>
        </mxCell>
        <mxCell id="M2jN3EJ-3cwMEduzCsDb-1" edge="1" parent="1" source="node_mhs_view_result" style="edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;exitX=0;exitY=0.5;exitDx=0;exitDy=0;entryX=1;entryY=0.5;entryDx=0;entryDy=0;defaultLabelBackgroundColor=page;labelPadding=0 4;" target="node_end">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
        <mxCell id="M2jN3EJ-3cwMEduzCsDb-2" edge="1" parent="1" source="node_petugas_report" style="edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;exitX=1;exitY=0.5;exitDx=0;exitDy=0;entryX=0;entryY=0.5;entryDx=0;entryDy=0;defaultLabelBackgroundColor=page;labelPadding=0 4;" target="node_end">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
        <mxCell id="N5uKEmIVF3VJ57IYkMZJ-2" edge="1" parent="1" source="node_mhs_do_exam" style="edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;defaultLabelBackgroundColor=page;labelPadding=0 4;entryX=1;entryY=0.5;entryDx=0;entryDy=0;" target="node_save_answer">
          <mxGeometry relative="1" as="geometry">
            <mxPoint x="720.0000000000002" y="820" as="targetPoint" />
          </mxGeometry>
        </mxCell>
        <mxCell id="N5uKEmIVF3VJ57IYkMZJ-3" edge="1" parent="1" source="node_start_session" style="edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;exitX=1;exitY=0.25;exitDx=0;exitDy=0;entryX=0;entryY=0.25;entryDx=0;entryDy=0;defaultLabelBackgroundColor=page;labelPadding=0 4;" target="node_mhs_do_exam">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
        <mxCell id="N5uKEmIVF3VJ57IYkMZJ-4" edge="1" parent="1" source="node_token_invalid" style="edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;exitX=1;exitY=0.5;exitDx=0;exitDy=0;entryX=0;entryY=0.5;entryDx=0;entryDy=0;defaultLabelBackgroundColor=page;labelPadding=0 4;" target="node_mhs_select">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
        <mxCell id="N5uKEmIVF3VJ57IYkMZJ-5" edge="1" parent="1" source="node_check_role" style="edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;jettySize=auto;html=1;exitX=1;exitY=0.5;exitDx=0;exitDy=0;entryX=0.56;entryY=0.03;entryDx=0;entryDy=0;entryPerimeter=0;defaultLabelBackgroundColor=page;labelPadding=0 4;" target="node_mhs_select">
          <mxGeometry relative="1" as="geometry" />
        </mxCell>
      </root>
    </mxGraphModel>
  </diagram>
</mxfile>
